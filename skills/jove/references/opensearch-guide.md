# OpenSearch guide

Tool: `jove_search_advanced`. Pass one object as `query_dsl`. The server chooses the index `content-library-v3`. Fields, types and the returned `_source` list are in [Search fields](search-fields.md). Keyword search has no query correction, translation, site ranking or grouping.

## Choose the query

| Need | Clause | Field kind |
| --- | --- | --- |
| Words in any order | `match` (add `"operator":"and"` to require all) | text |
| Words in order | `match_phrase` | text |
| A title the user may have misspelled | `match` with `"fuzziness":"AUTO"` | text |
| One query over several fields | `multi_match` | text |
| An exact value: product, subtype, DOI, tag, id | `term`, `terms` | keyword, number |
| A date or number bound | `range` | date, number |
| Combine | `bool`: `must` and `should` score, `filter` and `must_not` do not | |

Text fields are analysed (lowercase, stemming, accent folding), so `term` on `title` misses. Keyword fields hold exact values, so `match` on `article_type` is wrong. Put exact constraints in `bool.filter`.

## Paging and counts

Public keys inside `query_dsl` are `query`, `size`, `from`, `sort` and `aggs`. `size` is 0–25, default 10. For the next page keep the same query and sort and raise `from` by the previous `size`; keep `from + size` at most 10,000. `size` 0 returns counts only and forces `from` 0. Totals come from `aggs`: there is no total-hit field. Aggregate on `article_type`, `content_group`, `article_sub_type` or `published_at`. A `views` metric must filter `views` `gte` 0 to drop the `-1` sentinel.

## Common mistakes

- Lowercase `content_group`: the values are `RESEARCH` and `EDUCATION`.
- `fuzziness` on `match_phrase`: not allowed. Use `match`, and add `match_phrase` only as a boost.
- `match_all` when a constraint does not fit: say the constraint cannot be expressed instead.
- `_source`, `highlight`, `inner_hits`, `post_filter`, `search_after`, `script`, `runtime_mappings` or `suggest`: leave them out.
- A `.keyword` subfield, `chapters_raw` or `authors_email`: these do not exist or are not searchable.
- Treating `indexed_at` or `updated_at` as a publication date: use `published_at`.
- Pairing `section_object.section_id` with `domain_id` and expecting one entry: the object is flattened.

## Recipes

Fuzzy title lookup, typos allowed, exact phrase ranked first:

```json
{"query_dsl":{"query":{"bool":{"should":[{"match":{"title":{"query":"wester blot transfr","fuzziness":"AUTO","operator":"and"}}},{"match_phrase":{"title":{"query":"wester blot transfr","boost":2}}}],"minimum_should_match":1}},"size":5}}
```

Phrase, education products, date bound, newest first:

```json
{"query_dsl":{"query":{"bool":{"must":[{"match_phrase":{"title":"cell division"}}],"filter":[{"terms":{"article_type":["jove_core","science_education"]}},{"range":{"published_at":{"gte":"2024-01-01"}}}]}},"sort":[{"published_at":"desc"}],"size":10},"lang_code":"en"}
```

Author and institution tokens, all required. These name strings are query shapes, not verified catalog records:

```json
{"query_dsl":{"query":{"bool":{"must":[{"match":{"title":"PCR"}},{"match":{"authors_searchable":{"query":"Jane Smith","operator":"and"}}},{"match":{"institution_searchable":{"query":"Harvard University","operator":"and"}}}]}},"size":10}}
```

Exact DOI. `10.3791/00000` is a shape. Substitute the user's DOI and do not cite this value. DOI is queryable and is not returned in `_source`.

```json
{"query_dsl":{"query":{"term":{"doi_number":"10.3791/00000"}},"size":5}}
```

Stored tag plus original-research subtype `"2"`. Substitute a tag the user already supplied.

```json
{"query_dsl":{"query":{"bool":{"filter":[{"term":{"tags":"pcr"}},{"term":{"article_sub_type":"2"}},{"term":{"content_group":"RESEARCH"}}]}},"size":5}}
```

A known section id is a `term` or `terms` on `section_object.section_id` or `section_object.domain_id`. Use a known integer supplied by the user or a returned `chapter_section_id` for `section_object.section_id`. A domain id belongs only in `section_object.domain_id`. Do not parse a browse ref or URL into an id.

Journal transcript, most-viewed, with the view sentinel excluded:

```json
{"query_dsl":{"query":{"bool":{"must":[{"match":{"transcript":"fluorescence microscopy"}}],"filter":[{"term":{"article_type":"journal"}},{"range":{"views":{"gte":0}}}]}},"sort":[{"views":"desc"}],"size":10}}
```

Second page of a 25-hit newest-first title phrase:

```json
{"query_dsl":{"query":{"match_phrase":{"title":"gel electrophoresis"}},"sort":[{"published_at":"desc"}],"from":25,"size":25}}
```

Research product counts. Education publications by month, plus mean views after dropping `-1`:

```json
{"query_dsl":{"query":{"term":{"content_group":"RESEARCH"}},"size":0,"aggs":{"by_product":{"terms":{"field":"article_type","size":20}}}}}
```

```json
{"query_dsl":{"query":{"bool":{"filter":[{"term":{"content_group":"EDUCATION"}},{"range":{"views":{"gte":0}}}]}},"size":0,"aggs":{"by_month":{"date_histogram":{"field":"published_at","calendar_interval":"month"}},"mean_views":{"avg":{"field":"views"}}}}}
```

Business videos under subject wording. Finance is from the supplied Business subject list; this returns matching videos, not subject or chapter documents. `domain_title` is text, so use `match`, not `term`.

```json
{"query_dsl":{"query":{"bool":{"must":[{"match":{"section_object.domain_title":{"query":"Finance","operator":"and"}}}],"filter":[{"term":{"article_type":"business"}}]}},"size":10}}
```

Business videos use `article_type` `business` on this video index. That is not chapter search. `leadership` is a title shape, not a verified record. The count drops the view sentinel:

```json
{"query_dsl":{"query":{"bool":{"must":[{"match":{"title":"leadership"}}],"filter":[{"term":{"article_type":"business"}}]}},"sort":[{"published_at":"desc"}],"size":10}}
```

```json
{"query_dsl":{"query":{"bool":{"filter":[{"term":{"article_type":"business"}},{"range":{"views":{"gte":0}}}]}},"size":0,"aggs":{"by_year":{"date_histogram":{"field":"published_at","calendar_interval":"year"}},"mean_views":{"avg":{"field":"views"}}}}}
```

If the call errors, report the failure. If hits and aggregations are empty, report no matches. Neither result grants subscriber access. Chapters, including Business chapters, use [chapter search](chapter-search.md), which has no product filter.
