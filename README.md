# JoVE for Claude

JoVE lets Claude search and browse JoVE research and education videos, find the moment in a video where something is shown, search textbook chapters, subject collections and Help Center articles, and build or edit playlists in your JoVE account. Claude asks you to sign in to JoVE the first time you use it. Results link back to jove.com, where playback follows your institution's JoVE access.

## What you can do

| Ask about | Tool |
| --- | --- |
| A scientific topic or technique | `jove_search_semantic` |
| Where in a video something is shown | `jove_search_caption_moments` |
| Exact words, names, dates, popularity, or counts | `jove_search_advanced` |
| Textbook chapters, including Business chapters | `jove_search_chapter` |
| A named subject, collection, or chapter | `jove_search_content_hierarchy` |
| Browsing subjects and their collections | `jove_browse_content_hierarchy` |
| How to use JoVE (playlists, quizzes, access) | `jove_search_support` |
| Which videos your account can add to a playlist | `jove_check_playlist_video_access` |
| Your playlists and their videos | `jove_list_playlists`, `jove_get_playlist` |
| Creating or editing a playlist | `jove_save_playlist`, `jove_update_playlist` |
| Embedding or exporting a playlist for your LMS | `jove_get_playlist_embed`, `jove_download_playlist_cc` |

Claude shows a draft playlist first and saves it only after you confirm. An edit changes only the playlist you approved; no tool deletes a playlist or changes anything else in your account.

## How to use it

Install the plugin, sign in to JoVE when Claude asks, then ask in plain language. For example:

- Find JoVE videos that explain the difference between mitosis and meiosis.
- Show me where the JoVE PCR video explains primer annealing.
- Make a JoVE playlist on cell division for my biology class.
- How do I share a playlist with my students?

## Your data

Signing in links your JoVE account to Claude, so JoVE can check which videos you can access and save playlists you approve. The plugin sends JoVE your requests to its tools (search words, filters, chosen videos and playlist titles). JoVE records each tool call (the tool, the search words, returned video IDs and whether it worked) with your JoVE user ID. It does not receive your Claude conversation history. Links in results carry standard tags (`utm_source=claude.ai`) so JoVE can count visits that came from Claude. See the [JoVE privacy policy](https://www.jove.com/about/policies).

## Help

[Using JoVE with Claude](https://help.jove.com/hc/en-us/articles/56527991489172-Using-JoVE-with-Claude) · [JoVE Help Center](https://help.jove.com)
