# airflow.providers.common.ai.example_dags.document_spec

The rules for one document type, kept in a YAML or JSON spec file apart from the Dag code.

`DocumentSpec` validates a spec file, such as `filings_10k.spec.yaml`, and checks documents
against it: which metadata each must carry, which values are allowed, which items a filing must
contain, and how chunks are labeled for embedding. The 10-K examples check each filing against
it before embedding. `DocumentSpec.model_json_schema()` gives the schema for editors and for
checking specs in CI.

This module defines no Dag, so the examples can import it without loading another example's Dag.

## Classes

## Module Contents

### *class* airflow.providers.common.ai.example_dags.document_spec.Section(/, \*\*data)

Bases: `pydantic.BaseModel`

An item a filing must contain, such as Item 1A, Risk Factors.

#### item *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### title *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### other_titles *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= []*

#### min_chars *: [int](https://docs.python.org/3/builtins/functions.html#int) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### *property* heading *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### extract(text)

Return this item's text, from its heading to the next item's heading, or "" without one.

The heading starts a line, carries `title` or one of `other_titles`, and matches in
any case and spacing, with either kind of apostrophe, and across the cell break of a
heading laid out as a table row, `| Item 1A. | Risk Factors |`. A table of contents
lists the heading too, with little text after it, so the longest span is taken.

### *class* airflow.providers.common.ai.example_dags.document_spec.EdgarSource(/, \*\*data)

Bases: `pydantic.BaseModel`

Which SEC EDGAR filings to fetch for a document type, and how EDGAR's fields fill its metadata.

#### forms *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

#### metadata *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [str](https://docs.python.org/3/builtins/stdtypes.html#str)]*

### *class* airflow.providers.common.ai.example_dags.document_spec.Source(/, \*\*data)

Bases: `pydantic.BaseModel`

Where documents of this type come from. Only the examples read it; the checks don't.

#### sec_edgar *: [EdgarSource](#airflow.providers.common.ai.example_dags.document_spec.EdgarSource) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

### *class* airflow.providers.common.ai.example_dags.document_spec.SpecCheck(/, \*\*data)

Bases: `pydantic.BaseModel`

What checking documents against a spec found: the documents passed on, and the filings held back.

#### spec *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### passed *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), Any]]*

#### held_back *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]]*

### *class* airflow.providers.common.ai.example_dags.document_spec.DocumentSpec(/, \*\*data)

Bases: `pydantic.BaseModel`

The rules for one document type: what each document must carry, and what it must contain.

#### json_schema *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)*

#### document_type *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### version *: [str](https://docs.python.org/3/builtins/stdtypes.html#str)*

#### required_metadata *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]* *= []*

#### vocabularies *: [dict](https://docs.python.org/3/builtins/stdtypes.html#dict)[[str](https://docs.python.org/3/builtins/stdtypes.html#str), [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[str](https://docs.python.org/3/builtins/stdtypes.html#str)]]*

#### required_sections *: [list](https://docs.python.org/3/builtins/stdtypes.html#list)[[Section](#airflow.providers.common.ai.example_dags.document_spec.Section)]* *= []*

#### min_section_chars *: [int](https://docs.python.org/3/builtins/functions.html#int)* *= 1*

#### chunk_label *: [str](https://docs.python.org/3/builtins/stdtypes.html#str) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### source *: [Source](#airflow.providers.common.ai.example_dags.document_spec.Source) | [None](https://docs.python.org/3/builtins/constants.html#None)* *= None*

#### *classmethod* load(path)

#### find_problems(metadata)

Say what a document's metadata is missing or has outside the allowed values.

#### build_label(metadata)

Build the chunk label from the document's metadata.

#### check(documents, \*, by_section=False)

Hold back filings that break the rules, with the reasons, and label the rest for embedding.

The items are looked for across all of a filing's documents, since the loader gives one
document per PDF page, and a filing is held back or passed whole. With `by_section`, a
filing that passes becomes one document per required item, with the metadata its
documents share and the item's heading as `section`, instead of its own documents.
