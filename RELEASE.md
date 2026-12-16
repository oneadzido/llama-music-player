# Llama Music Player v2.0.1

**Release date:** December 16, 2026

## Overview

Version 2.0.1 keeps playback-scope song counts aligned with the service-owned full playlist and the service's committed favorite state.

## Fixed

- **Playback-scope count consistency:** Calculates each draft scope against a snapshot of MusicService's full playlist rather than the independently refreshed MusicLibrary cache, preventing entries already removed through unavailable-file reconciliation from being counted again.
- **Favorite count consistency:** Uses the service's committed favorite values when calculating the scope dialog's counts.

## Preserved

- MusicService remains the authority for playlist membership and favorite state.
- Scope counts are calculated against the full playlist, not only the currently selected scope.
- Existing genre, artist, album, folder, and loose-track filter enumeration remains backed by MusicLibrary.
