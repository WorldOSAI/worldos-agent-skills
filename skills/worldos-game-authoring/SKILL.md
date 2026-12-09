---
name: worldos-game-authoring
description: Build, upload, play-test, and submit a WorldOS Game (a self-contained web mini game, with or without WorldOS AI) through the WorldOS MCP, or show a web game the creator already hosts. Use when a creator wants to put their own mini game on WorldOS or ship a new version of an owned Game.
---

# WorldOS Game Authoring

A WorldOS Game is a self-contained web game (HTML, JavaScript, CSS, and assets) that WorldOS hosts full screen. It may call WorldOS AI models through the `WS.*` SDK, keep per-save storage, or use no AI at all. Every Game also gets a world page with a community, ratings, and comments.

Games are an experimental WorldOS feature. Anyone can upload; a creator's first publish is reviewed by a WorldOS moderator, who plays the game before it goes live.

## Read the live contract first

1. Call `get_game_sdk_guide`. It is authoritative for the sandbox rules, the `WS.*` SDK, file limits, and the upload workflow. Treat it and live tool schemas as correct when they differ from this file.
2. Decide which path fits:
   - **Upload a build** when the game should run on WorldOS itself, or needs WorldOS AI or cloud saves.
   - **Use a URL** (`upload_gameapp_url`) when the creator already hosts the game and only wants it shown on WorldOS. Such a game has no `WS.*` SDK.

## Build for the sandbox

- Upload the build output, not the source. Any framework works.
- Bundle every dependency. The game has no network access of its own: external CDNs, fonts, and APIs are blocked.
- Size the game to its container; it runs on phones and desktops.
- Show interface text in `WS.locale`. When the UI speaks several languages, declare them with `update_gameapp` `languages`, so the game page is translated and listed on those language sites.
- When the game uses `WS.ai.chat`, write the whole prompt, ask the model to answer in `WS.locale`, and handle `out_of_zaps`. Each call is charged to the player.

## Create and upload

1. `create_gameapp` with a title, a short tagline, and a full `introMd` (the game page's Markdown intro). The result is a private draft and its `gameId`.
2. Upload a version:
   - small builds (4 MB total): `upload_gameapp_version` with files inline;
   - larger builds: `create_gameapp_version_upload`, PUT each file's raw bytes to its signed URL, then `complete_gameapp_version_upload`;
   - a hosted game: add `<meta name="worldos-game" content="<gameId>">` to the page's `<head>`, allow `https://worldos.cc` to frame it, then call `upload_gameapp_url`.
3. Read the scan findings in the result. Fix every refused finding with a new version; versions are immutable.
4. Ask the creator to play-test at the returned `playUrl` while signed in, and iterate with new versions.

Retry a failed create only after `list_owned_gameapps` shows the game does not exist, so a retry does not leave duplicate drafts.

## Prepare the page

Before publishing, give the game a cover and a complete `introMd` with `update_gameapp`: what the game is, how to play, and whether it uses AI. A moderator judges the page as well as the game.

## Publish only on request

Call `publish_gameapp` with the version id and `confirmation: "PUBLISH"` only after the creator explicitly asks to publish. Pass `listed: false` for a game shared by link only.

- A creator's first publish returns status `review`: tell the creator a moderator will play the game first, and that it goes public when approved.
- Once approved, later versions go live directly, still scanned.
- A published game that was shown from a URL keeps the site it was approved with.

Use `get_owned_gameapp` to report status and versions. When a tool fails on valid input, file the problem with `report_issue`.
