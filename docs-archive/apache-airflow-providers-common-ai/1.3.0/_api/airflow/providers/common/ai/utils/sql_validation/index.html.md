# airflow.providers.common.ai.utils.sql_validation

SQL safety validation for LLM-generated queries.

Uses an allowlist approach: only explicitly permitted statement types pass.
This is safer than a denylist because new/unexpected statement types
(INSERT, UPDATE, MERGE, TRUNCATE, COPY, etc.) are blocked by default.

## Attributes

## Exceptions

## Classes

## Functions

## Module Contents

### airflow.providers.common.ai.utils.sql_validation.resolve_sqlglot_dialect(dialect_name)

Normalize a SQLAlchemy dialect name to a sqlglot dialect.

Returns `None` (dialect-agnostic parsing) for empty, non-string, or
unknown inputs, so a bad dialect value never breaks SQL validation.

* **Parameters:**
  **dialect_name** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- A SQLAlchemy `dialect_name` (e.g. `"postgresql"`).
* **Returns:**
  The matching sqlglot dialect (e.g. `"postgres"`), or `None`.
* **Return type:**
  [str](https://docs.python.org/3/builtins/stdtypes.html#str) | None

### airflow.providers.common.ai.utils.sql_validation.DEFAULT_ALLOWED_TYPES *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[type](https://docs.python.org/3/builtins/functions.html#type)[sqlglot.exp.Expr], ...]*

### airflow.providers.common.ai.utils.sql_validation.READ_ONLY_METADATA_TYPES *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[type](https://docs.python.org/3/builtins/functions.html#type)[sqlglot.exp.Expr], ...]*

### *exception* airflow.providers.common.ai.utils.sql_validation.SQLSafetyError

Bases: [`Exception`](https://docs.python.org/3/builtins/exceptions.html#Exception)

Generated SQL failed safety validation.

### airflow.providers.common.ai.utils.sql_validation.parse_sql(sql, \*, dialect=None, allow_multiple_statements=False)

Parse SQL into statements, enforcing the empty- and multi-statement guards only.

Shared by [`validate_sql()`](#airflow.providers.common.ai.utils.sql_validation.validate_sql) (which then applies statement-type checks) and by
callers that need the parsed AST for their own analysis -- e.g. table-reference
extraction for `allowed_tables` enforcement -- without the read-only allow-list.

* **Parameters:**
  * **sql** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- SQL string to parse.
  * **dialect** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- SQL dialect for parsing (`postgres`, `mysql`, etc.).
  * **allow_multiple_statements** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether to allow multiple semicolon-separated
    statements. Default `False` -- multi-statement input can hide a dangerous
    operation after a benign one.
* **Returns:**
  List of parsed sqlglot Expression objects (never empty).
* **Raises:**
  [**SQLSafetyError**](#airflow.providers.common.ai.utils.sql_validation.SQLSafetyError) -- If the SQL is empty, cannot be parsed, or contains multiple
  statements when not permitted.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list)[sqlglot.exp.Expr]

### *class* airflow.providers.common.ai.utils.sql_validation.TableScan

Bases: `NamedTuple`

Result of [`collect_table_references()`](#airflow.providers.common.ai.utils.sql_validation.collect_table_references).

#### tables *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]]*

#### unverifiable_sources *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

### airflow.providers.common.ai.utils.sql_validation.collect_table_references(statements, allowed_functions=frozenset())

Walk parsed statements and report every real table they reach, scope-correctly.

This is the AST half of `allowed_tables` enforcement: it returns the concrete
base tables a query reaches (including those nested in subqueries, CTEs, JOINs, set
operations, `DESCRIBE`, and DML) as `(catalog, schema, table)` so the caller can
check each against its allow-list, plus a list of constructs that cannot be checked
and must therefore be rejected while an allow-list is active.

Handled carefully (each was a confirmed bypass before it was closed):

- **CTE references are excluded by lexical scope, not by name.** A table is treated
  as a CTE only when a `WITH` *enclosing that reference* defines the name (see
  `_is_in_scope_cte()`); a same-named CTE in a sibling/inner query no longer
  hides a real top-level table. A DML *target* is always a real table (you cannot
  write to a CTE, so a same-named CTE does not shadow it), but DML *sources* follow
  normal CTE scoping -- a CTE used as an INSERT/UPDATE source is not flagged.
- **Catalog-qualified references are reported with their catalog**, so the caller
  rejects `otherdb.public.orders` instead of matching it to `public.orders`.
- **Unverifiable constructs are listed, not silently dropped:** nameless
  table-valued functions (`dblink`), `TABLE('name')` row sources
  (`exp.TableFromRows`), `SHOW`, dynamic SQL (`EXEC`/`Command`), the
  `TABLE <name>` shorthand (which sqlglot parses incorrectly, leaking the
  `TABLE` keyword as a column), a **quoted identifier** (case-sensitive on the engine but
  matched case-insensitively here, so `"Orders"` could otherwise reach a table
  distinct from the allow-listed `orders`), **any inline comment** --
  comments are where parser-vs-engine differentials hide (MySQL executable
  `/*! ... */`, `--` not followed by whitespace, `#`) -- and **COPY**
  (file/program I/O whose data channel is not a table).
- **Any function sqlglot does not recognize is rejected (fail-closed).** A function
  whose argument is a file path or a SQL string -- `pg_read_file` (a file),
  `query_to_xml` (SQL over another table), a scalar `dblink` (a remote database) --
  reaches data with no `exp.Table` node for the walk to catch. Rather than enumerate
  every such function (a denylist is unbounded, engine-specific, and fails *open* on
  anything missed), this rejects every unrecognized function: sqlglot models these as
  `exp.Anonymous`, while ordinary builtins (`count`, `lower`) parse to typed
  `exp.Func` subclasses. Legitimate builtins sqlglot does not type
  (`json_build_object`, `jsonb_agg`, `age`) and bespoke UDFs are also
  `exp.Anonymous`; pass their names in `allowed_functions` to permit them. This is
  consistent with the module's allowlist philosophy -- an incomplete allow-list refuses
  a query (recoverable), it never leaks.

* **Parameters:**
  * **statements** ([*list*](https://docs.python.org/3/builtins/stdtypes.html#list) *[**sqlglot.exp.Expr* *]*) -- Parsed sqlglot statements (from [`parse_sql()`](#airflow.providers.common.ai.utils.sql_validation.parse_sql)).
  * **allowed_functions** ([*frozenset*](https://docs.python.org/3/builtins/stdtypes.html#frozenset) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *]*) -- Case-folded names of otherwise-unrecognized functions to
    allow (e.g. `{"json_build_object"}`). Empty by default, so every function
    sqlglot cannot type is rejected while an allow-list is active.
* **Returns:**
  A [`TableScan`](#airflow.providers.common.ai.utils.sql_validation.TableScan) of real table references and unverifiable constructs.
* **Return type:**
  [TableScan](#airflow.providers.common.ai.utils.sql_validation.TableScan)

### airflow.providers.common.ai.utils.sql_validation.validate_sql(sql, \*, allowed_types=None, dialect=None, allow_multiple_statements=False, allow_read_only_metadata=False, dialect_readings=None)

Parse SQL and verify all statements are in the allowed types list.

By default, only a single SELECT-family statement is allowed. Multi-statement
SQL (separated by semicolons) is rejected unless `allow_multiple_statements=True`,
because multi-statement inputs can hide dangerous operations after a benign SELECT.

SQL that contains a comment or a Unicode-escaped identifier or string such as
`U&"..."` is rejected: callers execute `sql` itself rather than the parsed
statements, so the checks only hold while the engine and sqlglot read the same
statement. Without a `dialect`, the SQL is also read as MySQL and PostgreSQL would
read it, unless `dialect_readings` names the readings to use instead.

Returns parsed statements on success, raises [`SQLSafetyError`](#airflow.providers.common.ai.utils.sql_validation.SQLSafetyError) on violation.

* **Parameters:**
  * **sql** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str)) -- SQL string to validate.
  * **allowed_types** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *[*[*type*](https://docs.python.org/3/builtins/functions.html#type) *[**sqlglot.exp.Expr* *]* *,*  *...* *]*  *|* *None*) -- Tuple of sqlglot expression types to permit.
    Defaults to `(Select, Union, Intersect, Except)`. When supplied, the
    caller takes full control of the allow-list and `allow_read_only_metadata`
    is ignored. The deep scan for data-modifying nodes still runs unless the
    allow-list admits a write, directly (`exp.Insert`) or through a base class
    (`exp.DML`).
  * **dialect** ([*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None*) -- SQL dialect for parsing (`postgres`, `mysql`, etc.).
  * **allow_multiple_statements** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Whether to allow multiple semicolon-separated
    statements. Default `False`.
  * **allow_read_only_metadata** ([*bool*](https://docs.python.org/3/builtins/functions.html#bool)) -- Also permit read-only metadata statements
    (`DESCRIBE`/`SHOW`) on top of the default read-only allow-list. Ignored
    when `allowed_types` is supplied. Note `SHOW` only parses to a metadata
    statement when a `dialect` that supports it is given. Default `False`.
  * **dialect_readings** ([*tuple*](https://docs.python.org/3/builtins/stdtypes.html#tuple) *[*[*str*](https://docs.python.org/3/builtins/stdtypes.html#str) *|* *None* *,*  *...* *]*  *|* *None*) -- Dialects to use when checking for comments and Unicode
    escapes if no `dialect` is given. By default, these checks use sqlglot's
    default dialect (`None`), MySQL, and PostgreSQL.
    Pass [`DATAFUSION_DIALECT_READINGS`](#airflow.providers.common.ai.utils.sql_validation.DATAFUSION_DIALECT_READINGS) for DataFusion.
* **Returns:**
  List of parsed sqlglot Expression objects.
* **Raises:**
  [**SQLSafetyError**](#airflow.providers.common.ai.utils.sql_validation.SQLSafetyError) -- If the SQL is empty, contains disallowed statement types,
  contains a comment or a Unicode escape, or has multiple statements when not
  permitted.
* **Return type:**
  [list](https://docs.python.org/3/builtins/stdtypes.html#list)[sqlglot.exp.Expr]

### airflow.providers.common.ai.utils.sql_validation.DATAFUSION_DIALECT_READINGS *: [tuple](https://docs.python.org/3/builtins/stdtypes.html#tuple)[[str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None), ...]* *= (None, 'postgres')*
