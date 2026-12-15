# Llama Music Player v2.0.1

**Release date:** December 15, 2026

## Overview

Version 2.0.1 keeps the Playback Scope dialog's Favorites count consistent with the committed favorite state shown in Playlist.

## Fixed

- Uses MusicService's committed favorite decisions when reconciling the Playback Scope dialog's cached library projection before calculating the Favorites count.
- Keeps favorite counts aligned after recent favorite changes without forcing a full library scan or changing playback scope behavior.

## Preserved

- MusicService remains the authority for playlist and favorite state.
- Favorite changes are committed immediately and protected from stale playlist restoration and background synchronization results.
- Favorite database writes remain targeted; no full library scan is introduced.
- Existing playback, scope, and three-tier playlist behavior.
