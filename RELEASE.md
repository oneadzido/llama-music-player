# Llama Music Player v2.3.3

**Release date:** December 27, 2026

## Overview

Version 2.3.3 restores reliable reuse of previously granted Storage Access Framework permissions in Metadata Editor and makes playlist-sync progress reflect actual snapshot changes.

## Fixed

- **Persisted file access:** Reuses the exact file-path-associated URI holding a persisted read/write grant, including when a legacy duplicate in Loose Tracks retains the grant. Existing grants are checked before provider capability queries, and temporary provider failures no longer erase the saved URI mapping.
- **Playlist-sync progress:** Keeps the overlay labelled “Syncing playlist” throughout the synchronization operation and reports only unique song paths added to or removed from the committed snapshot. Folder-discovery and startup cache-population counts are not presented as synchronized songs; after the persistent overlay is cleared, every successful sync displays a localized “Playlist synced” toast, regardless of the number of changes.

## Preserved

- Absolute filesystem paths remain the canonical identity for songs and file operations; document URIs remain access references.
- `MusicService` remains the playback authority. Folder discovery and playlist reconciliation remain separate stages; existing playback, playlist, folder-management, metadata, and locale behavior is otherwise unchanged.
