# airflow.providers.common.ai.document_parsers.html

Read the text an HTML page shows, for [`DocumentLoaderOperator`](../../operators/document_loader/index.html.md#airflow.providers.common.ai.operators.document_loader.DocumentLoaderOperator).

## Functions

## Module Contents

### airflow.providers.common.ai.document_parsers.html.html_to_text(markup)

Return the text an HTML page shows, in document order, as blocks separated by a blank line.

Paragraphs, headings, list items and other block elements each start a block, and `<br>`
starts a line. Each table row becomes one `| cell | cell |` line. Left out: `<head>`,
`<script>`, `<style>`, `<template>` and `<noscript>`, elements with the `hidden`
attribute or `display: none` in their `style` attribute, and the hidden header of an
inline XBRL filing (`ix:header`). Content hidden any other way, such as by a style sheet
rule, `visibility: hidden` or a closed `<details>`, comes through. A leading byte-order
mark is dropped.
