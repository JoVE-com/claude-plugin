# Semantic search

Tool: `jove_search_semantic`. Use it for conceptual video discovery. Exact names, a DOI, sorting, pages and counts belong to keyword search ([OpenSearch guide](opensearch-guide.md)). For the topic-discovery flow and when to add caption moments, read [Video moments](video-moments.md).

## Arguments

| Field | Rule |
| --- | --- |
| `query` | Natural-language science topic. This tool does not translate it. |
| `top_k` | Explicit 5, or 15–50, default 30. Other values are stored as 30. Single-query `top_k` is candidate hits, not a unique-video count and not a page. With `query_groups`, it is the maximum number of distinct articles. |
| `filter` | Metadata filter. Keep a `category_name` clause so the product scope is explicit. Fields: [Search fields](search-fields.md). Syntax, traps and recipes: [Pinecone filters](pinecone-filters.md). An invalid filter fails with `invalid_request`; fix it and retry. |
| `lang_code` | Localizes returned video links and, when available, titles. Snippets stay as indexed. |

No `from`, `sort`, or cursor exists. Do not invent pagination.

```json
{"query":"polymerase chain reaction principles and laboratory workflow","top_k":15,"filter":{"category_name":{"$in":["jove_core","science_education"]}},"lang_code":"en"}
```

## Optional query groups

Omit `query` when sending `query_groups`. Each group has `scope` `research` or `education`, a `queries` list, and optional `filter` and `weight`. Education includes business. Send one group per scope. The tool merges a repeated scope, splits the scope weight across its distinct queries, and returns at most `top_k` articles. A group filter is ANDed with its scope. `relevancy_score` in that mode is a fused rank score, not comparable with a single-query score. A failed variant is omitted when another variant succeeds.

## Present the hits

```text
hits → group by article_id → keep the first hit → show only the requested count
```

Cite `source.video` and the returned title. `content` is a snippet, not a translated transcript. A `content` that starts with `Excerpt withheld:` is not content: share that video's title and link only and say its excerpt is not available for the linked account. Section chunks can repeat one article. A listed video is discovery, not playback permission.
