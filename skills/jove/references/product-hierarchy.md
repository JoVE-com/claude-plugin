# Product hierarchy

Hierarchy search finds a named node. Browse walks from subjects. Search results have no browse `entity_ref`; do not pass a search hit to browse. Business, Book, Quiz, High Schools, and Visualize have no hierarchy browse. Business chapters are not in this search or browse; use [chapter search](chapter-search.md). A useful sketch is Product → Subject → chapter → videos. That sketch is not a stage list. Units, structural tabs, and wrappers are not navigable and are not request stages. Keyword or semantic search may still find some of their videos.

| Product | Group | What browse returns |
| --- | --- | --- |
| CORE | EDUCATION | Collections, then chapters, then videos. Topics stay transparent. |
| SCIENCE_ED | EDUCATION | Collections whose children are videos. |
| LAB_MANUAL | EDUCATION | Biology and Chemistry as flat lab lists. Prep and student-protocol recordings are variants of a lab, not extra labs. |
| EOE | RESEARCH | Collections, then chapters, then videos. |
| JOURNAL | RESEARCH | Subject sections as collections. The videos stage is a sample of at most 25; the child count is the article total when that count is present. |

Checked-in walk roots are CORE 2, SCIENCE_ED 3131, LAB_MANUAL 3844, EOE 16782, and JOURNAL 4109. They are not browse refs and are not automatic article section filters. The source describes 13 Journal sections and 32 labs per Lab Manual subject; show the returned count when it differs.

## Browse

Tool: `jove_browse_content_hierarchy`. Start at subjects. Copy `entity_ref` into the next `parent_ref`. Map the singular `children.type` to the plural request `stage`:

| `children.type` | Next `stage` |
| --- | --- |
| `collection` | `collections` |
| `chapter` | `chapters` |
| `video` | `videos` |

`subject_overview` is optional for a returned subject ref; `video_limit` is 1–10 and defaults to 3. Browse is not paginated. Titles stay English. `lang_code` rewrites `page_url` only. A missing count is unknown, not zero. An absent education overview omits its counts rather than guessing.

```json
{"stage":"subjects","audience":"education"}
```

```text
subjects result → parent_ref = entity_ref → map children.type to plural stage
```

Audience is `education` or `research`. A ref from the other audience does not switch audiences. Video rows may have an id and title without `page_url`; do not invent a watch URL.

## Search

Tool: `jove_search_content_hierarchy`. English query fields only. Translate the user's wording to English before calling; the tool does not. `entity_types` are `subject`, `topic`, `collection`, and `chapter`. `video` is not an entity type. Matching videos can still appear inside a hit. `product_types` are `CORE`, `SCIENCE_ED`, `LAB_MANUAL`, `EOE`, and `JOURNAL`. `size` is 1–25. `offset` is 0–1000. `lang_code` rewrites `page_url` only. `total` is the reported match count for this query, not proof of playback access.

```json
{"query":"cell division","entity_types":["chapter"],"product_types":["CORE"],"size":10,"offset":0,"lang_code":"en"}
```

Cite `page_url` when it is present. An error is a failed lookup. An empty `results` list is no match. Do not broaden the query after either outcome without saying so.
