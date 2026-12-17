# Chapter search

Tool: `jove_search_chapter`. Send a keyword `query`. `size` is 1–25 and defaults to 10. `lang_code` rewrites `chapter_page_url` and `chapter_title`. It does not translate the query. The thumbnail URL stays on the canonical host.

This call has no product filter. `product_types`, `article_type`, and `chapter_product_type` are not inputs. Hierarchy search and browse do not contain Business chapters, so use this tool for chapter wording, including Business. After a hit, read `chapter_product_type`. The response model allows `CORE`, `BUSINESS`, `EOE`, and `SCIENCE_ED`. How many Business chapters are indexed was not checked live.

```json
{"query":"short-term financing","size":10,"lang_code":"en"}
```

```json
{"query":"large animal models","size":5,"lang_code":"cn"}
```

Cite `chapter_page_url` when it is present. `chapter_section_id` is the returned chapter node id. It is a numeric JoVE section id and can scope videos through `section_object.section_id` in advanced search. Do not parse a browse ref or URL into an id. Video-index membership may be missing or stale; an empty response is not proof that the chapter has no videos. An error is a failed lookup. An empty list is no match.

Business conceptually follows Product → Subject → chapter → videos. Its subjects are Accounting, Finance, Macroeconomics, Marketing, and Microeconomics. The single JoVE Business wrapper, topic/unit, and KEY TERMS AND CONCEPTS tab are structural layers, not browse stages. This describes the supplied Business tree, not a new browse API.

Business videos are a different call. Filter `article_type` `business` with [keyword search](opensearch-guide.md).
