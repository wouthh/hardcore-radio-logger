---
title: A snapshot association conflict stops the whole sync until the planner accepts the case
author: Wout
date: 2026-11-29
branch: fix/spotify-title-correction
id: l-351ab18b
scope: repo
status: active
src: agent
touches:
  - hcr_sync/spotify_sync.py
  - tests/test_spotify_recording_registry.py
---

## Decided
- `run-once` re-raises `SpotifyAssociationConflict`, so one unresolvable playlist entry fails every timer run (and the user-unit notification) until code or data changes. The error text is deliberately redacted, so find the entry by replaying the cached snapshot.
- Two real causes (Nov 2026) are now accepted instead of refused: Spotify correcting the title text of an already-owned recording (same provider ID and same ISRC means same recording), and releases of one song (single and album, same ISRC) already owned by two local labels in one canonical group (each recording keeps its current owner; nothing is re-owned).

## Watch out
- Real ownership changes still fail closed: a different song on an owned ID, an unowned recording in a multi-owner group, or registry and asset owners disagreeing for one recording.

In the code: diagnose with a copy of the DB (sqlite backup), `spotify_work.cached_snapshot(con, playlist_id)` (sync_state key `spotify_membership:<playlist>`), then `spotify_sync._snapshot_association_plan(con, snapshot)` and read the raising frame's `key`, `items`, `known_owners`, `existing_track_id`. No Spotify request needed.
