# Llama Music Player v2.0.1

**Release date:** December 15, 2026

## Overview

Version 2.0.1 keeps playback-scope counts aligned with the service-owned full playlist and uses the latest committed favorite state when calculating those counts. Playlist favorite changes are also committed immediately and protected from stale playlist restoration and background synchronization results.

## Fixed

- **Playback-scope count consistency:** Calculates each draft scope against a snapshot of MusicService's full playlist rather than the independently refreshed MusicLibrary cache, preventing entries already removed through unavailable-file reconciliation from being counted again.
- **Favorite count consistency:** Uses the service's committed favorite values when calculating the scope dialog's counts.
- **Immediate favorite commitment:** Commits each favorite toggle directly to MusicService instead of staging changes in PlaylistActivity until pause or sorting.
- **Favorite synchronization:** Preserves the service's latest committed favorite values when a previously assembled playlist scan or restoration result is published.
- **Playlist state:** Updates the service-owned full, scoped, and current playlists immediately, saves the playlist snapshot, and persists favorite values through the existing database worker.

## Preserved

- MusicService remains the authority for playlist membership and favorite state.
- Favorite database writes remain targeted and transactional; no full library scan is introduced for favorite changes or scope counting.
- Existing playback, scope, and three-tier playlist behavior.
