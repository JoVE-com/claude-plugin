# Video moments

Tool: `jove_search_caption_moments`. It finds the caption or in-video chapter where something is explained or shown and returns a `deep_link` that opens the video at that second. Moments are optional. The video answers the topic: a concept, technique, surgery or research area. A moment answers a part under that topic: a mechanism, procedure, process, flow or step. Use moments after a quick video lookup when the question asks for such a part of a great-match video, after a title lookup when the user names a step, method, reagent or equipment, or on their own when the user asks where in a video something happens. Answer formats are in [Response structure](response-structure.md).

## Flows

```text
topic ("videos on X", "how does Y happen?")
  jove_search_semantic(top_k 15, category_name filter) → unique article_ids, best first
  great-match check on the top 5 → 0..3 ids
    0  → answer from the lookup; offer to find where in one of them
    1+ → whole topic or a part under it?
         whole topic → the videos alone, no moments call
         a part      → jove_search_caption_moments(query = the part, as the video explains it,
                         filter page_id $in ids, group_by "video", top_k ≤ 3, max_per_video 2)
                       → keep the moments whose text explains the part

title (pasted, partial or misspelled)
  jove_search_advanced(fuzzy match on title + match_phrase boost, size 5)
    0 hits → jove_search_semantic(query = the title words, top_k 15)
  none matches       → say the title was not found; show the closest 3
  two match equally  → "Did you mean A or B?", no moments
  one matches        → details named (method, step, reagent, equipment)?
                         yes → moments with query = those details, top_k 1, max_per_video 3
                         no  → the video alone; offer to find a part of it

where in a video
  jove_search_caption_moments(query) → moments with deep_link
```

## Great match

Judge at most the top 5 distinct videos. Ask for moments for at most 3.

- **Topic:** the title, or the passage it matched, is about the user's exact subject: the same technique, organism, structure or instrument, not a neighbouring one. When the user names a method or equipment, the hit mentions it.
- **Title:** the title contains the user's distinctive words, allowing typos and word order, and no other hit matches as well.

A near miss gets no moments: jump links into the wrong video mislead. `relevancy_score` from `query_groups` is a fused rank, never a match signal.

## Whole topic or a part

Ask: does the answer take the whole video, or one part of it?

| Question | What it asks for | Moments |
| --- | --- | --- |
| "How does PCR work?" | The PCR video's whole subject | None. A link to 2:49 would skip denaturation. |
| "Videos on western blotting" | A technique | None |
| "How is food prepared in plants?" | The process under photosynthesis | Yes: sunlight, water and carbon dioxide turned into glucose |
| "What happens during primer annealing?" | A step of PCR | Yes |
| "How is the donor kidney attached in a rat kidney transplant?" | A procedure in a surgery | Yes |

The user often describes a part in their own words without naming the topic: "how plants make food" is photosynthesis. Recommend the topic video, answer their exact question, and link the moment that explains it.

## The moment query

Write the part the user asked about as the video would explain it, as a short phrase: "sunlight, water and carbon dioxide turned into glucose", "loading samples into the gel wells". Not the video title or topic: a title embeds close to the Title and Introduction chapters, which the tool never returns, and a whole topic matches whichever caption lists the most keywords. Send `lang_code` on the moments call too.

Read each returned moment's `text` and keep it only if it explains the part. A moment that only mentions the words is dropped.

## Recipes

A process under a topic: the lookup finds the photosynthesis video, then one moment answers the question. `10001` stands for the `article_id` the lookup returned:

```json
{"query":"how plants make food from sunlight, water and carbon dioxide (photosynthesis)","top_k":15,"filter":{"category_name":{"$in":["jove_core","science_education"]}},"lang_code":"en"}
```

```json
{"query":"sunlight, water and carbon dioxide turned into glucose","moment_type":"captions","top_k":1,"group_by":"video","max_per_video":2,"filter":{"page_id":{"$in":[10001]}},"lang_code":"en"}
```

A step inside a technique, for two great matches. `10001` and `10002` stand for the `article_id` values the lookup returned:

```json
{"query":"western blot transfer to a membrane","top_k":15,"filter":{"category_name":{"$in":["journal","jove_core","science_education"]}},"lang_code":"en"}
```

```json
{"query":"assembling the transfer sandwich","moment_type":"captions","top_k":2,"group_by":"video","max_per_video":2,"filter":{"page_id":{"$in":[10001,10002]}},"lang_code":"en"}
```

Misspelled title plus equipment. `10001` stands for the `_source.id` of the one match:

```json
{"query_dsl":{"query":{"bool":{"should":[{"match":{"title":{"query":"wester blot semi dry transfr","fuzziness":"AUTO","operator":"and"}}},{"match_phrase":{"title":{"query":"wester blot semi dry transfr","boost":2}}}],"minimum_should_match":1}},"size":5},"lang_code":"en"}
```

```json
{"query":"semi-dry transfer apparatus","moment_type":"captions","top_k":1,"group_by":"video","max_per_video":3,"filter":{"page_id":{"$in":[10001]}},"lang_code":"en"}
```

## Arguments

| Field | Rule |
| --- | --- |
| `query` | One string. A list (1–30 distinct, each ≤ 500 characters) works only when the server enables multi-query mode; otherwise retry with one string. |
| `moment_type` | `captions` (default) or `in_video_chapter`. |
| `top_k` | 1–20. With `group_by` `"video"` it counts videos. |
| `group_by`, `max_per_video` | `"video"` returns one object per video; `max_per_video` 1–20, default 3, only with `group_by`. |
| `filter` | `page_id` `$in` integer ids to stay inside chosen videos. Other fields: [Search fields](search-fields.md), syntax: [Pinecone filters](pinecone-filters.md). |
| `product_category` | `research` and/or `education`, default both. |
| `min_score` | 0–1. Leave it out on a `page_id` call: the videos are already chosen. For a free search 0.5 is a starting point; scores are not calibrated and are lower for short queries. |
| `include_context` | Adds lead-in caption text where available. Captions only. |

The call is rejected when queries × `top_k` × (`max_per_video` when grouped, else 1) is above 150 for captions or 100 for chapters. Lower one. Overview chapters (Title, Introduction, Results, Discussion and similar) are never returned, and nor are captions inside them.

## Edge cases

- **No great match:** answer from the lookup alone, with no moments call.
- **Whole topic:** recommend the video alone, with no moments call.
- **No moment explains the part:** some videos have no captions or chapters indexed, and some moments only mention the words. Still recommend the video with its link and say no jump points were found.
- **Withheld excerpt:** a `text` that starts with `Excerpt withheld:` is not content. Link the moment by its time only and say the excerpt is not available for the linked account.
- **`warnings`:** mention them briefly; a failed moments call never cancels the video recommendation.
