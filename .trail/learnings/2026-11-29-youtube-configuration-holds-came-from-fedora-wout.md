---
title: "YouTube configuration holds came from Fedora's yt-dlp lacking the Node challenge solver"
author: Wout
date: 2026-11-29
branch: fix/youtube-challenge-solver
id: l-bcf0a710
scope: repo
status: active
src: agent
touches:
  - hcr_sync/youtube_adapter.py
  - tests/test_youtube_adapter.py
---

## Decided
- Recurring YouTube `configuration` holds (Nov 2026, most timer runs) were not a local config problem. Fedora's yt-dlp package vendors the EJS challenge-solver scripts only for deno and bun, and neither is installed, so Node could not solve YouTube's n challenge. Formats went missing, downloads failed, and yt-dlp's stderr mentions "JavaScript runtime", which the failure classifier maps to `configuration`.
- The app now passes `--remote-components ejs:github` (Wout chose this over a pip-installed yt-dlp-ejs). yt-dlp fetches the solver for its own version, checks the SHA3-512 hash pinned in the installed yt-dlp, and caches it, so it tracks Fedora yt-dlp updates with no manual step.
- It also passes `youtube:player_js_variant=tv`: ejs 0.8.0 failed on YouTube's late-Nov players with `a.addOnDisposeCallback is not a function` on every Node version. yt-dlp 2026.11.23 made `tv` the default; drop the argument once the installed yt-dlp is at least that version.

## Tried and ruled out
- Changing Node versions (22, 24, 26): Node was detected fine, and the solver error was identical on each.
- A pip `--user` yt-dlp-ejs: it must match the yt-dlp minor version, so it breaks silently after a distro update.

## Watch out
- Diagnose with `yt-dlp -v --ignore-config --js-runtimes node:<path> ... --simulate <url>` and read the `[jsc]` lines. A successful search does not mean downloads work, because missing formats only fail at download time.
