# Search fields

What each search tool lets you filter or query, what it returns, and what the server always adds. Syntax and recipes live in [Pinecone filters](pinecone-filters.md) and the [OpenSearch guide](opensearch-guide.md).

| Tool | Engine | Filter or query with | Returns |
| --- | --- | --- | --- |
| `jove_search_semantic` | Pinecone, article chunks | `filter` on the article fields plus `section` | One row per chunk |
| `jove_search_caption_moments` | Pinecone, caption and chapter windows | `filter` on the article fields plus the moment fields | Moments with `deep_link` |
| `jove_search_support` | Pinecone, Help Center pages | `query` and `top_k` only (no filter) | Help articles |
| `jove_search_advanced` | OpenSearch `content-library-v3` | `query_dsl` on the queryable fields | `_source` allowlist only |

## Pinecone filter fields

The server checks every filter against these lists before searching. An unknown field, an unknown operator or a wrong value type fails with `invalid_request` and a fix.

### Article fields

On every record that `jove_search_semantic` and `jove_search_caption_moments` search. A missing value is stored as `false`.

| Field | Kind | Note |
| --- | --- | --- |
| `page_id` | int | The article id: `article_id` in semantic results, `_source.id` in keyword results |
| `category_id`, `category_child_id`, `parent_id` | int | `category_child_id` is not the article id |
| `views` | int | View count |
| `pinecone_date` | int YYYYMMDD | The only date for ranges, e.g. `20240101` |
| `category_name` | enum | `journal`, `encyclopedia_of_experiments`, `jove_core`, `science_education`, `lab_manual`, `lab_manual_procedure`, `lab_manual_prep`, `business`, `school` |
| `published_date` | str | Display text such as `05 March 2024`; equality only, never a range |
| `title`, `url`, `doi_number` | str | Exact whole value |
| `tags` | str | One comma-joined string; equality on the whole string only |
| `is_byte` | bool | |
| `siblings` | str list | |
| `author`, `author_firstName`, `author_lastName`, `institutions`, `departments` | name list | Stored lowercase without periods; the server lowercases your value |

### Semantic search adds

| Field | Kind | Note |
| --- | --- | --- |
| `section` | enum | `title`, `authors`, `institutions`, `departments`, `tags`, `chapters`, `seo_title`, `byte_title`, `transcript`, `overview_content`, `summary_content`, `materials_content`, `representative_result_content`, `additional_content`, `discussion_content`, `conclusion_content`, `acknowledgements_content`, `introduction_content`, `citations_content` |

### Caption moments adds

| Field | Kind | Note |
| --- | --- | --- |
| `section` | enum | `caption_timestamps`, `in_video_chapter_timestamps`; the tool sets it from `moment_type` |
| `start_caption_s`, `end_caption_s` | number | Caption windows |
| `start_in_video_chapter_s`, `end_in_video_chapter_s`, `in_video_chapter_duration_s` | number | Chapter windows |
| `total_duration_s` | number | Video length in seconds |
| `in_video_chapter_index`, `in_video_chapter_count` | int | `index` is 0-based |
| `in_video_chapter_title` | str | Exact chapter title, e.g. `Procedure` |
| `in_video_chapter_is_overview` | bool | The tool always excludes `true` |

The tool always ANDs your filter with its own clauses: the `section` of the chosen `moment_type`, the `product_category` scope (when one is chosen), and the exclusion of overview chapters (Title, Introduction, Conclusion, Results, Representative Results, Discussion, Overview, Summary). A filter cannot widen them: `{"in_video_chapter_title": "Results"}` returns nothing. `content`, `context_text`, `content_raw`, `corrections` and the bookkeeping fields are not filterable.

## Pinecone results

- **Semantic:** `serial_no`, `article_id`, `relevancy_score`, `title`, `published`, `doi_number`, `section`, `views`, `article_type`, `content`, `source.video`, `source.text`. One row per matched chunk, so one article can repeat.
- **Caption moments:** see [Response structure](response-structure.md).
- **Help Center:** `serial_no`, `relevancy_score`, `title`, `source_url`, `content`, `support_video_url`.

## OpenSearch fields — `jove_search_advanced`

Text fields are analysed (lowercase, stemming, accent folding); `match` and `match_phrase` search them. Keyword fields hold exact values; `term` and `terms` filter them.

| Need | Field | Type |
| --- | --- | --- |
| Titles | `title`, `byte_title` | text; no `.keyword` subfield |
| Body sections | `transcript`, `summary_content`, `introduction_content`, `overview_content`, `materials_content`, `discussion_content`, `representative_result_content`, `citations_content`, `additional_content`, `disclosures_content`, `acknowledgements_content` | text |
| Chapter words | `chapters_searchable` | text |
| Names | `authors_searchable`, `institution_searchable` | text, folded |
| Exact names | `authors_exact`, `institution_exact`, `department_exact` | keyword, lowercase folded |
| Product | `article_type` (values as `category_name` above), `content_group` (`RESEARCH` or `EDUCATION`, uppercase) | keyword |
| Subtype | `article_sub_type`: `"0"` Methods, `"1"` Case Report, `"2"` Original Research, `"3"` Review, `"4"` Rapid Report, `"9"` Editorial | keyword |
| Dates | `published_at` (publication); `indexed_at`, `updated_at` (ingestion only) | date |
| Ids and exact values | `id` (long), `category_id` (int), `doi_number`, `tags`, `child_id`, `institution_id`, `is_byte`, `siblings`, `video_status` | keyword unless noted |
| Known section | `section_object.section_id`, `section_object.domain_id` (int), `section_object.domain_title` (text), `section_object.domain_type` (keyword) | object, not nested |
| Popularity | `views` | long; `-1` means unknown |

`doi_number` uses `__unknown__` for a missing DOI. `business` videos have `content_group` `EDUCATION`; only `journal` and `encyclopedia_of_experiments` are `RESEARCH`. Do not query `authors_email`, `authors_raw`, `institution_raw` or `chapters_raw`.

### Returned

Returned `_source`: `id`, `title`, `byte_title`, `published_at`, `article_type`, `category_id`, `authors_exact`, `institution_exact`, `content_group`, `views`, `url`.

Other fields can be queried but are never returned. The server trims any `_source` you send to that list, rejects `script` and `runtime_mappings` anywhere, and strips unknown top-level keys such as `post_filter`, `search_after` and `suggest`. Do not send `highlight`, `inner_hits`, `stored_fields`, `script_fields` or `docvalue_fields`: they bypass the `_source` allowlist. Counts come from `aggs` with `size` 0. `lang_code` localizes `url` and, when available, `title`.
