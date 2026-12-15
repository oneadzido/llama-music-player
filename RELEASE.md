# Llama Music Player v2.0.0

**Release date:** December 15, 2026

## Overview

Version 2.0.0 commits pending playlist favorite selections before a newly tapped song can begin a playback transition, preventing the transition from rebuilding the playlist with stale favorite values.

## Fixed

- Commits staged favorite changes to `MusicService` before requesting playback of the next song from Playlist Activity.
- If the service binding is not ready when a song is tapped, defers that song request until the service is connected and the pending favorites have been committed.

## Preserved

- MusicService remains the authority for favorite state, playlist membership, and playback transitions.
- Favorite changes remain batched, and persistence continues through the existing database worker.
- Existing playlist scope, grace-period, sorting, and playback behavior.
