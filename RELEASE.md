# Llama Music Player v1.9.5

**Release date:** December 14, 2026

## Overview

Version 1.9.5 keeps the visible playlist stable during folder synchronization and refreshes it from the completed playlist published by MusicService.

## Fixed

- **Playlist synchronization display:** Suppresses individual song-discovery events from changing the visible Playlist Activity while a playlist sync is active. The existing `DISPLAY_PLAYLIST` publication refreshes the completed service-owned playlist after synchronization.
- **Playlist consistency:** Preserves the existing search, sort, scroll-position, and current-song presentation paths by using the established service refresh rather than incrementally constructing the visible list.

## Preserved

- Song-discovery progress remains available to the existing folder-sync progress presentation.
- NavigationController continues disabling conflicting navigation actions during playlist synchronization.
- MusicService remains the authority for the current playlist and playback state.
