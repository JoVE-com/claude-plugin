# Response structure

Read this with the tool reference, after the call, before formatting. Copy each URL from the named field. Write concise Markdown: one short lead, then bullets or a small comparison table. Use ordinary `[title](url)` hyperlinks, including video links. Skip a row's link when that field is missing, blank, or `N/A`.

These tools answer discovery, catalog lookup, chapter or hierarchy navigation, and Help Center lookup. Account changes, trending lists, analytics SQL, the current video, uploads, tickets, and trials are not in the result.

```text
returned fields → one lead → remaining rows → counts only from returned count fields
```

## Shared

`serial_no` and `relevancy_score` are retrieval rank. The lead is the row whose returned text best answers the question, which may not be rank 1. Compare rows only on properties both include (`views`, dates, product, institution, authors). Skip a property that is blank, `NA`, or `N/A`. Copy a count from a returned count field or an `aggregations` bucket. The number of rows on the page is not a catalog total. A tool error names the failed lookup. An empty `hits`, `results`, or list means this query matched nothing.

**Withheld excerpts.** A `content` or `text` value that starts with `Excerpt withheld:` is not video content. Never quote, paraphrase or summarise it, and never describe what that video explains. Rank and recommend the video by title and link only, and say its excerpt is not available for the linked JoVE account. A caption-moments `warnings` entry gives the count of such videos.

## Discovery — `jove_search_semantic`

Lead with the video that best answers the question, `[title](source.video)`, and a brief reason grounded in its `content` (or its title when the excerpt is withheld). Weigh research and education results by topic fit and any audience, depth, or product the user asks for. Treat introductory coverage as a preference only when the user requests it. List the remaining unique `article_id` values in bullets or a table with their links and any relevant product, view count, or publication date. Keep the first chunk per `article_id`. `top_k` is candidate hits, not a video count. Use `source.text` only when `source.video` is not an http(s) URL and `source.text` is.

Product labels: `journal` JoVE Journal; `encyclopedia_of_experiments` JoVE Encyclopedia of Experiments; `jove_core` JoVE Core; `science_education` JoVE Science Education; `lab_manual`, `lab_manual_procedure`, `lab_manual_prep` JoVE Lab Manual; `business` JoVE Business.

Moments are optional; [Video moments](video-moments.md) decides. **Whole topic:** recommend the video with what it covers and no jump links. **A part under the topic** (a mechanism, procedure, process, flow or step): recommend the topic video, answer the user's exact question in two to four sentences from the moment's `text` (or the video's `content`), then link each kept moment, `At [mm:ss](deep_link) it explains …`, computed from the moment's start second. Other great matches get their best moment. The remaining hits go under **Also relevant** with no jump links.

Whole topic ("How does PCR work?"):

```text
**Recommended video**
[PCR: The Polymerase Chain Reaction](source.video) — Walks through the full cycle: denaturation, primer annealing and extension.

**Also relevant**
- [Next title](source.video) — article_type · views
```

A part under the topic ("How is food prepared in plants?"):

```text
**Recommended video**
[Photosynthesis](source.video) — Plants make food by photosynthesis. Chlorophyll captures sunlight, water from the roots and carbon dioxide from the air are turned into glucose, and the plant uses the glucose for energy and growth.
At [02:10](deep_link) it explains how sunlight, water and carbon dioxide become glucose.

- [Second great match](source.video) — reason. At [03:05](deep_link) it shows …

**Also relevant**
- [Next title](source.video) — article_type · views
```

**No great match.** List the videos as above with no jump links, then offer to find where in one of them the topic is covered.

```text
These are the closest JoVE videos; none covers <topic> directly.

- [Title](source.video) — what it covers instead
```

## Title lookup

One match: `[title](url)` with product and date when returned. When the user named a step, method, reagent or equipment, add its jump links; otherwise offer to find a part of the video. No moment explains the named detail: keep the video and say no jump points were found. Two equally close titles: ask **Did you mean** with both linked, and wait for the answer. No match: say the title was not found and list the closest three.

```text
Did you mean [Title A](url) or [Title B](url)?
```

## Video moments — `jove_search_caption_moments` (version 2.2)

The response is `{moment_type, results, warnings?}`; `moment_type` echoes the request. `results` is a flat list, best first, for one query; for a multi-query call it is an object `{"<query>": [...]}` with one best-first list per query (present every query, empty when it failed or had no hits). The same video can appear several times.

**`moment_type` `captions` (default): one caption per result.** Lead with `[title](deep_link)` of the first result and a one-line reason from its `text` (or its title when the excerpt is withheld). List others as `[mm:ss](deep_link)` with mm:ss computed from `start_caption_s` (there is no `label` field), adding `in_video_chapter.title` when present. Each result has `article_id`, `title`, `url_video`, `url_text`, `total_duration_s`, `start_caption_s`, `end_caption_s`, `score` (2 decimals), `deep_link` and `text`; `in_video_chapter {index, title}` only when the caption lies in a chapter; `context_text` / `context_start_s` only with `include_context` and only where available (windows that start a chapter, or have no lead-in cue within 10 s in the same chapter, have none).

**`moment_type` `in_video_chapter`: one in-video chapter per result.** Each result has the article fields above plus `in_video_chapter {index, count?, title, start_s, end_s, score, deep_link, text?}`. Link `[title — chapter title](in_video_chapter.deep_link)`; `text` is the chapter transcript (cut to 2000 characters; absent when none) for a one-line reason. `index` is 0-based and `count`, when present, is the video's total chapters; `title` can be an empty string. Results carry no captions or moments.

**`group_by: "video"` (optional; omit for the flat lists above): one object per video, best first.** Use it when the user wants the best videos for a step plus a few best moments in each; `top_k` then counts videos and fewer can come back. `max_per_video` (integer 1-20, default 3, only with `group_by`) limits the moments per video; the reply grows with `top_k * max_per_video`, so keep both small. The response also has `group_by: "video"`. Each video has `article_id`, `title`, `url_video`, `url_text`, `total_duration_s` (when known) and `moments[]` (best first; `moments[0]` is the video's best). `captions`: `in_video_chapters [{index, title}]` (when any) and per moment `chapter_index` (when in a chapter), `start_caption_s`, `end_caption_s`, `score`, `deep_link`, `text`. `in_video_chapter`: `in_video_chapter_count` (when known) and per moment `index`, `title`, `start_s`, `end_s`, `score`, `deep_link`, `text?`. Lead with `[title](moments[0].deep_link)`; link each other moment with its own `deep_link` (there is no video-level link).

An in-video chapter is a titled part inside that one video, not a course/book chapter and not a video that is itself a course chapter. Link `url_video` for the whole video. `score` compares only within one response. Overview chapters (exact titles Title, Introduction, ...; case and punctuation variants too once records carry the index-time flag) are never returned (nor captions inside them). Request arguments, limits and multi-query rules are in [Video moments](video-moments.md). When enabled, a multi-query call has its own list per query (no combined ranking); present them per query. `warnings` (only when present) lists queries that failed or localization problems (titles left in English); mention it briefly. `moments_per_video`, `include_in_video_chapters` and `research_only` no longer exist. The response has no `query` echo.

## Catalog — `jove_search_advanced`

One intro line, then hits in returned order. Link `_source.url`. Add `article_type` (labels above), `institution_exact`, `authors_exact`, `published_at`, and `views` only when present. `_score` is query rank, not a recommendation. Counts come from `aggregations` only. This response has no total-hit field; `hits` length is the page.

## Comparison or explanation

Start with a direct answer supported by returned content. Compare relevant options in a small table or parallel bullets and mark missing information. A general explanation uses a short answer plus a few supporting bullets and returned links. Include a video recommendation when a returned result directly supports the answer.

## Explore the topic further

For topic discovery, comparisons, or explanations, use hierarchy search to find relevant chapters, subjects, or collections if the results in hand lack them. For Business chapters, use chapter search and check that the returned product is `BUSINESS`. After the main answer, add a short **Explore further** list with each resource's type, linked title, and what it adds to the topic. Use `page_url` for hierarchy results and `chapter_page_url` for chapter search. Prefer specific matches and omit the section if no relevant linked resource was returned.

## Counts, dates, or popularity

Lead with the requested count, period, or ranking. Use returned aggregations for totals, a compact table for grouped counts, and returned order for explicitly sorted hits. State the filter, period, and page limits where they apply. Label most-watched results by popularity.

## Chapter — `jove_search_chapter`

`[chapter_title](chapter_page_url)`, then `chapter_product_type` and `videos_count` when present. When `related_videos_summary` is present, use that sentence for the related count. Titles inside it are labels, not links.

## Hierarchy search — `jove_search_content_hierarchy`

`[title](page_url)` with `type`, `product`, and `articles_count` when present. `articles_count` is an article membership count, not a video count. `total` is the reported match count; `size` and `offset` are this page. Nested `videos` stay unlinked, in returned relevance order.

## Browse — `jove_browse_content_hierarchy`

List rows in returned order. Link `page_url` when present. State `children.count` and `video_count` only when the key is present; a missing count is unknown. `subject_overview` videos are most-watched in returned order (`id`, `title`, `views`) and have no page URL. `total` is the stage size.

## Support — `jove_search_support`

For a share link, embed code, or account action, lead with the next step the user can take in JoVE. Link the known public item page if useful, then give the documented steps and Help Center reference. A walkthrough link opens instructions. Never present it as the requested quiz, playlist, or article player. If the user already signed in, continue from the relevant JoVE screen.

`support_video_url` is set only when the article has a Guidde embed; otherwise it is null. Lead with the lowest `serial_no` whose `support_video_url` is a non-empty URL: `[title](support_video_url)`. If every value is null or absent, omit that line until a result includes it. Do not lift a URL out of `content`. Then concise how-to or troubleshooting bullets from the most relevant article's `content`, supplemented by other relevant returned articles. Then `## References`: `[title](source_url)` in ascending `serial_no` (rank 1 is most relevant). Keep references focused on the task, most relevant first. Answer from the articles. Do not add ticket, trial, or sign-in controls.

```text
[Walkthrough title](support_video_url)

- Step taken from content.

## References

- [Article title](source_url)
```
