---
name: worldos-game-authoring
description: Build, upload, play-test, and publish a WorldOS Game (a self-contained web mini game, with or without WorldOS AI) through the WorldOS MCP, or show a web game the creator already hosts. Use when a creator wants to put their own mini game on WorldOS or ship a new version of an owned Game.
---

# WorldOS Game Authoring

A WorldOS Game is a self-contained web game (HTML, JavaScript, CSS, and assets) that WorldOS hosts full screen. It may call WorldOS AI models through the `WS.*` SDK, keep per-save storage, or use no AI at all. Every Game also gets a world page with a community, ratings, and comments.

Games are an experimental WorldOS feature. Anyone can upload. An upload that meets every submission rule goes live at once, with no moderator; WorldOS can still take a game down.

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

## Meet the submission rules

`get_game_sdk_guide` lists the rules; the live guide wins. In short:

- A cover, a one-line tagline, an `introMd` of 300+ characters (what the game is, its goal, how to play, the controls), and the game's real name as the title.
- A finished game: at least 100 KB of the game's own HTML/JS/CSS and at least 1 MB in total with its images and sound. Base64 assets written into the code, engines and libraries (Phaser, three.js, PixiJS, React, jQuery, `.wasm` runtimes, files under `vendor/`) count toward neither; keep them in their own files.
- Every file bundled (nothing loaded from another site) and a `<meta name="viewport">` tag in the entry HTML.

Build the complete game before uploading it. Prototypes and demos do not meet the rules.

## Create and upload

1. `create_gameapp` with a title, a short tagline, a full `introMd`, and a `coverUrl`. The result is a private draft and its `gameId`.
2. Upload a version:
   - small builds (4 MB total): `upload_gameapp_version` with files inline;
   - larger builds: `create_gameapp_version_upload`, PUT each file's raw bytes to its signed URL, then `complete_gameapp_version_upload`;
   - a hosted game: add `<meta name="worldos-game" content="<gameId>">` to the page's `<head>`, allow `https://worldos.cc` to frame it, then call `upload_gameapp_url`.
3. Read the result:
   - `submitted: true`: the game is live (`gameStatus: published`) for every player. A hosted (URL) game, or one WorldOS took down earlier, waits in `review` for a moderator instead.
   - `submitted: false`: the version is a private draft the creator can play at `playUrl`; `missing` lists every rule it misses. Fix page items with `update_gameapp` and build items with a new version, then upload again.
   - Fix every refused scan finding with a new version; versions are immutable.

An upload that meets every rule is public at once, and so is every later version of a live game. Before uploading a build that meets the rules, confirm the creator wants it live now.

Retry a failed create only after `list_owned_gameapps` shows the game does not exist, so a retry does not leave duplicate drafts.

## Reach the home page

A live game joins the WorldOS home page (the Mini games row and recommendations) once its creator has played it on WorldOS for at least 10 minutes with their own account. Tell the creator to open `playUrl` and play.

## publish_gameapp

Rarely needed. Call it with `confirmation: "PUBLISH"` only when the creator explicitly asks: to publish an earlier version, or to list the game by link only (`listed: false`). It applies the same rules.

- A published game that was shown from a URL keeps the site it was approved with.

Use `get_owned_gameapp` to report status and versions. When a tool fails on valid input, file the problem with `report_issue`.
