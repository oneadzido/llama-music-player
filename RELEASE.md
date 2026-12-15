# Llama Music Player v2.0.0

**Release date:** December 15, 2026

## Overview

Version 2.0.0 commits playlist favorite changes immediately and protects them from stale playlist restoration and background synchronization results.

## Fixed

- Commits each favorite toggle directly to MusicService instead of staging changes in PlaylistActivity until pause or sorting.
- Routes every favorite tap through an explicit service command, preserving command order with subsequent playback requests.
- Preserves the service's latest committed favorite values when a previously assembled playlist scan or restoration result is published.
- Retains favorite decisions received before playlist rows are restored, then applies them as the service publishes the playlist.
- Updates the service-owned full, scoped, and current playlists immediately, saves the playlist snapshot, and persists favorite values through the existing database worker.

## Preserved

- MusicService remains the authority for playlist and favorite state.
- Favorite database writes remain targeted and transactional; no full library scan is introduced.
- Existing playback, scope, and three-tier playlist behavior.
