# airflow.providers.common.ai.example_dags.sec_edgar

SEC EDGAR as a source of documents, for any spec with a `source.sec_edgar` section.

Nothing here is specific to one form type: the spec says which forms to fetch, how EDGAR's fields
fill its metadata, and what each filing must contain. Each filing is saved as a file for
`DocumentLoaderOperator` to parse, and its documents are checked against the spec afterwards.
The 10-K examples import this module, which has no Dag, and pass it the `User-Agent` for SEC's
requests: SEC requires a contact name and email on every EDGAR request.

## Attributes

## Functions

## Module Contents

### airflow.providers.common.ai.example_dags.sec_edgar.log

### airflow.providers.common.ai.example_dags.sec_edgar.download_filing(ticker, folder, spec, user_agent)

Save a company's latest filing of the forms `spec` names under `folder`, unless it is there.

Each filing has a path of its own, `<cik>/<accession number>/<document>`, so a filing saved by
an earlier run is not downloaded again. `user_agent` is sent with every request to SEC, and
must give a name and contact email. Returns the loader's arguments for the filing: the file,
and the metadata the spec's source maps from EDGAR's fields.

### airflow.providers.common.ai.example_dags.sec_edgar.check_filing(documents, spec)

Check a loaded filing against `spec`, and cut it into the items the spec requires.

Returns the spec check: one labeled document per item in `passed`, or, when the filing
breaks the spec, nothing passed and the reasons in `held_back`. Embedding a filing whose
items cannot be found would index its cover pages and boilerplate instead.
