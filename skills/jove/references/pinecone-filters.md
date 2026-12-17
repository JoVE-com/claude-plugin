# Pinecone filters

The `filter` argument of `jove_search_semantic` and `jove_search_caption_moments`. Fields and types are in [Search fields](search-fields.md). Send an object; a JSON string also works. Leave it out, or send `{}`, for no filter.

## Syntax

```text
filter   = { field: value }                       shorthand for $eq
         | { field: { operator: value, ... } }
         | { "$and": [filter, ...] } | { "$or": [filter, ...] }
operator = $eq $ne                    any field
         | $gt $gte $lt $lte          int or number fields only
         | $in $nin                   non-empty list, at most 10,000 values
```

Several fields in one object are ANDed. `$and` and `$or` take a non-empty list of objects.

## Traps

- **Dates:** range on `pinecone_date` (`20240101`), never on `published_date`. `published_date` is display text.
- **Missing values are `false`** on article records. To require a value use `{"doi_number": {"$ne": false}}`. `$exists` is accepted but always true here.
- **Ids are integers:** `page_id` `12345`, not `"12345"` (digit strings are converted).
- **Names** are stored lowercase without periods: `"J. Smith"` is searched as `"j smith"`. Only whole stored names match.
- **Tags** are one comma-joined string. Use keyword search for a single tag.
- **Semantic search:** always keep a `category_name` clause so the product scope is explicit.
- **Caption moments:** your filter is ANDed with the tool's section, product and overview-chapter clauses. It can narrow them, never widen them.

## Errors

A rejected filter fails before any search with `invalid_request: filter.<path>: <fix>`. Fix the named path and call again.

| Message contains | Fix |
| --- | --- |
| `is not valid JSON` | Send an object, or valid JSON text |
| `unknown field for ...; use one of: ...` | Pick a listed field; check [Search fields](search-fields.md) for that tool |
| `is not a Pinecone operator` | Use one of the operators above |
| `range operators need a numeric field` | Range a number; for dates use `pinecone_date` |
| `expected an integer ...`, `expected a number` | Send a number, e.g. `page_id` `12345` |
| `unknown section ...` or `unknown category_name ...` | Use a listed value |
| `takes a non-empty list`, `must be a non-empty list of objects` | Give `$in`, `$nin`, `$and` or `$or` at least one item |

## Recipes

Names, ids and dates below are shapes, not catalog records. Substitute the user's values.

Product scope, education only:

```json
{"query":"polymerase chain reaction principles","top_k":15,"filter":{"category_name":{"$in":["jove_core","science_education"]}},"lang_code":"en"}
```

Topic sections: match the method text of research videos, not their titles or citations:

```json
{"query":"western blot transfer to nitrocellulose","top_k":15,"filter":{"$and":[{"category_name":{"$in":["journal","encyclopedia_of_experiments"]}},{"section":{"$in":["materials_content","transcript"]}}]}}
```

Published from 2024 on:

```json
{"query":"CRISPR knockout in zebrafish","top_k":15,"filter":{"category_name":{"$in":["journal"]},"pinecone_date":{"$gte":20240101}}}
```

By an author, with a DOI present:

```json
{"query":"patch clamp recording","top_k":15,"filter":{"$and":[{"category_name":{"$in":["journal"]}},{"author":{"$in":["jane smith"]}},{"doi_number":{"$ne":false}}]}}
```

Popular videos only:

```json
{"query":"cell culture passaging","top_k":15,"filter":{"category_name":{"$in":["jove_core","science_education","journal"]},"views":{"$gte":1000}}}
```

Moments inside one video, grouped:

```json
{"query":"loading samples into the gel wells","moment_type":"captions","top_k":1,"group_by":"video","max_per_video":3,"filter":{"page_id":{"$in":[10001]}}}
```

One chapter of a video:

```json
{"query":"preparing the transfer stack","moment_type":"in_video_chapter","top_k":3,"filter":{"page_id":{"$in":[10001]},"in_video_chapter_title":"Procedure"}}
```

Research-only moments:

```json
{"query":"perfusion of the mouse heart","moment_type":"captions","top_k":5,"product_category":["research"],"min_score":0.5}
```
