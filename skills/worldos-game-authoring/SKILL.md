---
name: worldos-game-authoring
description: Build, upload, and publish a WorldOS Game (a self-contained web mini game, with or without WorldOS AI) through the WorldOS MCP, or show a web game the creator already hosts. Use when a creator wants to put their own mini game on WorldOS or ship a new version of an owned Game.
---

# WorldOS Game Authoring

A Game is a self-contained web game that WorldOS hosts full screen, with its own world page. It may use WorldOS AI and cloud saves through the `WS.*` SDK.

1. Call `get_game_sdk_guide` first. It is authoritative for the SDK, sandbox, file limits, and the publishing rules; follow it over this file.
2. Design before coding: write a one-page plan (goal, core loop, content, difficulty, screens, art style) and agree it with the creator.
3. Before writing code, read the craft skills with `get_game_craft_skill`: `game-feel`, `game-ui-ux`, `audio-design`, plus the game's genre and engine skill (the guide lists them). Apply them while building, in small steps with the guide's test loop: bundle every file (no CDNs or external fonts), add a viewport tag, show text in `WS.locale`, report each finished run's 0–100 score with `WS.score.submit` and declare achievements in `worldos.json` (`WS.achievement.unlock`), and ship the cover image as `cover.webp` (or `.png`/`.jpg`) at the build's root; cover links are refused. Use real sound files from the free commercial-use libraries the guide lists, or your own sound generation if you have it (Codex, ChatGPT), not beeps synthesised in code; base the cover on a real gameplay screenshot; and ask the creator for a 15–30 s recording of real play with its sound, shipped as `gameplay.mp4`: a game cannot go live without one.
4. Before uploading, check the game against every item of the guide's "How to build a finished game" bar. `create_gameapp` with title, tagline, and `introMd` (what the game is, its goal, how to play, the controls).
5. Upload the build output: `upload_gameapp_version` (inline, 4 MB) or `create_gameapp_version_upload` → PUT files → `complete_gameapp_version_upload`. For a game the creator already hosts: `upload_gameapp_url`.
6. Read the result. `submitted: true` means a new game is in review, usually done within 15 minutes (a live game's update is public at once). Otherwise it stays a private draft and `missing` lists what to fix: page items via `update_gameapp`, build items via a new version.

Rules in brief: at least 90 KB of game logic (code with its comments, strings, and text taken out) and 1 MB of files the game actually loads; engines, libraries, cover images, and files the code never names do not count. An upload that meets every rule is submitted by itself, so confirm with the creator before uploading the final build. A new game goes public once it passes review and the creator has played it for 10 minutes: ask them to play it meanwhile.

Call `publish_gameapp` only when the creator asks (an earlier version, or `listed: false`). Check `list_owned_gameapps` before retrying a failed create. Report tool failures with `report_issue`.
