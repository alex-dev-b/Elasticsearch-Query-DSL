# Elasticsearch Query DSL

A collection of Elasticsearch Query DSL requests organized by feature area, covering
core queries, full-text search, aggregations, search API features, and index
performance tuning.

## Format

Each subfolder contains a `requests.txt` file with raw HTTP-style requests
(`GET`/`POST`/`PUT`/`DELETE`) that can be pasted directly into the Kibana Dev
Tools console.

## Structure

| Folder | Contents |
|---|---|
| `query-dsl/term-query` | Exact-value matching with `term` |
| `query-dsl/bool-query` | `must` / `filter` / `must_not` / `should` / `minimum_should_match` |
| `query-dsl/range-query` | Numeric, date, date-math, and `date_range` field queries with `relation` |
| `query-dsl/match-query` | Full-text `match` with analyzers, operators, and fuzziness |
| `query-dsl/querystring-query` | `query_string` with Lucene syntax and field boosting |
| `query-dsl/prefix-wildcard-query` | `prefix` and `wildcard` partial-value matching |
| `query-dsl/regexp-query` | Pattern matching with `regexp` |
| `query-dsl/fuzzy-query` | Typo-tolerant search with `fuzzy` |
| `query-dsl/span-query` | Positional text search with `span_near` |
| `query-dsl/geo-query` | `geo_point` mapping, `geo_distance`, `geo_bounding_box` |
| `query-dsl/nested-query` | Nested object mapping and the `nested` query |
| `query-dsl/percolate` | Reverse search with the `percolator` field type |
| `aggregations/` | Metric, bucket, and pipeline aggregations |
| `search-api/highlighting` | Result highlighting (`unified`, `plain`, `fvh`) and term vectors |
| `search-api/suggestions` | Phrase suggester with direct generators |
| `search-api/search-templates` | Search templates with Mustache scripting |
| `search-api/source-filtering` | `_source` includes/excludes and reindexing |
| `search-api/scroll-api` | Pagination over large result sets with the Scroll API |
| `performance/custom-analyzer` | Custom analyzer with `edge_ngram` tokenizer and completion suggester |
| `performance/segment-merging` | Index segment inspection and `_forcemerge` |

## Indices used across examples

`documents-books-v1`, `mylogs-apache-v1/v2`, `sample-book-v1/v2`,
`locations-v1`, `alerts-ip-v1`, `browsers-v1`, `test-documents-v1..v4`,
`countries-list-v1..v3`, `vacations-calendar-v1`.
