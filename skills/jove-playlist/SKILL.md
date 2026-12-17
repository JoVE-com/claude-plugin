---
name: jove-playlist
description: "Help users build, refine, find, save, update, or share JoVE playlists. Use the linked account’s eligible videos, show each unsaved draft as a numbered list by section, and save to JoVE only after the user confirms it."
---

# JoVE playlists

Check which playlist tools the connection advertises. Choose the target language and its JoVE code as described in the `jove` skill; load `jove` for the language rule if it is not already loaded. Pass that code as `lang_code` on discovery tools, `jove_check_playlist_video_access`, `jove_list_playlists`, `jove_get_playlist`, `jove_save_playlist` and `jove_update_playlist`; the playlist tools require it, so send `en` explicitly for English. Write the playlist title and section names in the target language, even when `lang_code` is `en` because JoVE has no pages in that language, as with Tamil. Video titles and links come from the tools unchanged. Apply each step below when its tool is available. For a how-to question, use `jove_search_support` directly. If playlist tools are unavailable, public discovery can still produce a suggested viewing order. Label it as an unsaved suggestion with unverified access. For an unavailable account action, give the documented JoVE steps.

## Build a playlist in the conversation

1. **Collect the topic.** Use the audience, desired count, research preference and selected videos already supplied. Ask one focused question if a missing topic or ambiguous term changes the search. For a syllabus, use its section headings in order and turn subheadings into search topics.
2. **Check for an existing playlist.** When `jove_list_playlists` is available, look through the user’s saved playlists, following `next_page` for up to five pages, before searching. If a title covers the same topic, show each match as a Markdown link, `[title](url)`, and ask whether to open it or create a new playlist; then end your turn. If the user picks an existing one, share its link and offer to open or edit it. A playlist in another language on the same topic still counts as a match; offer to prepare a copy in the target language. Continue with a new draft only after the user says to create one. Skip this check when the user already asked for a new, separate or additional playlist, or is editing a saved one.
3. **Find candidates.** Use `jove_search_semantic` for a topic or complementary teaching questions. For grouped queries use `query_groups` with the relevant education or research scopes. Use `jove_search_content_hierarchy` for a named collection or chapter and `jove_browse_content_hierarchy` to walk from subjects using returned browse references. Keep semantic `article_id` values, nested hierarchy video `id` values, or a numeric `entity_ref` from a browse row of type `video`. Subject, collection and chapter references identify containers. Merge duplicate article IDs and skip videos already selected. When a semantic `content` starts with `Excerpt withheld:`, judge that video by its title and relevance only and do not describe it.
4. **Verify access and curate.** When available, call `jove_check_playlist_video_access` with the candidate IDs for the linked user. Build the eligible selection from IDs confirmed as eligible. If `notice` is `no_eligible_videos`, do not draft or save: say the linked account’s access does not cover these videos and follow the `not_entitled` row below. If it is `some_ineligible`, say how many were left out. When a profile tool such as `get_user_info` is advertised, its subscription status applies to the account; otherwise eligibility comes only from the access check. For IDs whose access cannot be checked, offer only an unsaved suggestion labeled “access unverified.” Lead with introductory material and follow with applications or deeper research. Keep the IDs and order in the conversation and report the actual count and any shortfall.
5. **Show the draft and stop.** “Create,” “build” or “make a playlist” means a draft, never a save. Show the title, then a numbered Markdown list with one item per section, in playlist order: the section name followed by a colon, with its videos as a numbered sub-list indented three spaces and restarting at 1. Write each video as a Markdown link, `[title](url)`, using the `url` from `jove_check_playlist_video_access`. Do not use a table, bare URLs or arrows. If the playlist has no section names, show the videos as one numbered list. Write the list as Markdown, not inside a code block. For example:

   ```
   1. Bedside essentials:
      1. [Hand hygiene](https://www.jove.com/v/13239)
      2. [Measuring Vital Signs](https://www.jove.com/v/10107)
   2. Airway and resuscitation:
      1. [Suctioning the Oropharyngeal Airway](https://www.jove.com/v/17355)
   ```

   End with “Save this to JoVE?” and end your turn. Do not call `jove_save_playlist` or `jove_update_playlist` in the turn that shows a draft, even when the request also says “save.”
6. **Refine and show it again.** Rename, move, remove or reorder items in chat. For “add five,” search for five new eligible videos, excluding existing IDs. For “make it five total,” keep five from the current selection when shrinking. Preserve unaffected sections. When research is turned off, remove research entries and only seek replacements if requested. After any change, show the full updated list, say what changed, and ask “Save this to JoVE?” again. Mark each video that the change added with a **New** tag after its link, for example `2. [Asepsis](https://www.jove.com/v/10265) **New**`. Videos that were already in the list carry no tag.
7. **Save only after a yes.** Call `jove_save_playlist` only when the user’s latest message confirms the list you last showed, such as “yes,” “save it” or “save this to JoVE.” “Looks good” alone approves the selection; ask whether to save it. Send exactly the title, sections and order shown, with access rechecked on the final IDs. If eligibility changed, show the revised list and ask again. After a save, link the playlist title to the returned `url`. If the write returns a processing status, give its playlist ID and use the detail tool to verify the saved contents when processing finishes.

**Prepare a playlist for another language.** When the user wants an existing playlist for a different-language audience, read it with `jove_get_playlist` with the target `lang_code`. Draft the same videos and order with the title and section names translated into the target language, show the list as in step 5, ask “Save this to JoVE?” and end your turn. On a yes, check access with the same `lang_code` and save a copy with `jove_save_playlist`; never overwrite the original unless the user asks to update it.

When the user leaves the count open, use these targets. A new topic targets 20 videos. Unnumbered expansion targets 25 additions. A request to compact removes about 30%, keeping at least one. A document targets three videos per heading, bounded to 20–60 total. These are targets subject to available eligible material.

## Work with a saved playlist

| Intent | Tool and next action |
| --- | --- |
| “Show my playlists” | Use `jove_list_playlists`. Show each playlist as a Markdown link, `[title](url)`, using its returned `url`. Page through results as needed. If titles collide, show the matches and ask which one. |
| “Open it” or “Share it” | Use `jove_get_playlist` with the selected playlist ID and return its link or share URL. If sharing is unavailable, explain that and use the Help Center for the manual step. |
| “Give me the embed” | Use `jove_get_playlist_embed` only when the user asks for an embed or iframe. Put an iframe in an HTML code block. For “embed URL only,” return the raw URL alone. If the status is not ready, explain why and use the Help Center for the manual step. |
| “Download CC” or “Add it to my LMS” | For a Common Cartridge file, call `jove_download_playlist_cc` with the saved playlist ID. Share the returned `download_url` as a link and say it expires in 5 minutes; if it has expired, call the tool again for a new one. If JoVE offers a library-only export, explain what would be left out and ask before requesting that version. If the status is unavailable, direct the user to **Add Playlist to LMS → Download CC** in JoVE. |
| “Edit this playlist” | Read the saved playlist first. Keep its playlist ID, section IDs and revision with the working selection. Apply edits in chat, show the updated list with what changed, tag each video that is not in the saved playlist with **New**, and ask before writing. Pass the revision as `expected_revision` on update. “Save a copy” calls `jove_save_playlist`. “Update this playlist” authorizes `jove_update_playlist` for that specific target. Clarify an ambiguous “save” when both outcomes are plausible. |
| A saved playlist has changed | Read it again, show the conflicting changes and ask which version the user wants. A failed embed request after a successful save only requires retrying `jove_get_playlist_embed`. |

## Errors and limits

A playlist tool error starts with a code. Explain it in plain words; never show the code alone.

| Code | What to do |
| --- | --- |
| `invalid_request` | Fix what the sentence names (title, section, IDs) and show the list again before any retry. |
| `not_entitled` | The linked account’s access does not cover this. Do not save. Explain it, then load `jove-account-help` for documented ways to get access. Never mention plans, prices, trials or checkout links. |
| `not_found` | The playlist is not in this account’s playlists. List them and ask which one. |
| `stale_revision` | Read the playlist again, show what changed and ask before updating. |
| `rate_limited` | Wait about a minute before one retry. Tell the user if it fails again. |
| `unavailable` | JoVE did not answer. Retry a read once; then say the lookup failed. It is not an empty result. |
| `write_uncertain` | JoVE may have saved it. Never call the write again for that draft. List playlists (or read the playlist for an update) and tell the user what is there. Write again only after the user confirms. |

If the app asks the user to sign in to JoVE again, the JoVE link expired. Continue after they reconnect.

Titles and section names are 1–255 characters. A playlist holds 1–800 distinct videos.

For example, “Build a 12-video cell division playlist for first-year students” supplies enough context to search. If the user already has a “Cell Division Basics” playlist, ask whether to open it or create a new one. Otherwise, or once the user says to create one, it produces a draft list and the question “Save this to JoVE?”; nothing is saved yet. “Move meiosis to the end” changes the working order and shows the list again; “Add five more” shows the full list with the five additions tagged **New**. “Save this to JoVE” then creates one playlist in that order. “Give me its LMS download” uses the saved playlist ID to request the Common Cartridge download.

## Product events under consideration

If the connection exposes event tools, use `send_playlist_initiated_event` once when creation begins, `send_playlist_draft_event` once when the first usable unsaved selection is presented, and `send_playlist_edited_event` after each user-requested change appears in the selection. Correlate events for one workflow and reuse the same event ID on delivery retries. A draft event records presentation; a later successful save can belong to the same flow. Analytics failure should never interrupt the user's playlist task or trigger another write.
