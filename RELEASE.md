# Llama Music Player v1.9.5

**Release date:** December 14, 2026

## Overview

Version 1.9.5 keeps the visible Playlist Activity stable during library synchronization and reconciles identified storage changes against affected song records, reserving full library scans for changes that cannot be resolved or require new-file discovery.

## Improved

- Refreshes metadata or removes an existing song by its resolved path without enumerating every selected folder.
- Uses a rate-limited full scan when a storage notification cannot be mapped to an existing song or requires discovery of a new file.
- Suppresses per-song discovery updates in an already-open Playlist Activity until the completed service playlist is published.

## Preserved

- Existing database source ownership and favorite state during metadata refreshes.
- MusicService ownership of the authoritative playlist and existing library-refresh broadcasts.
- Existing storage-observer filtering, debounce behavior, and folder-scan progress handling.
- Existing playlist progress reporting and service-owned playback state.
