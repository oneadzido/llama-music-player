# Llama Music Player v2.3.3

**Release date:** December 27, 2026

## Overview

Version 2.3.3 restores reliable reuse of previously granted Storage Access Framework permissions in Metadata Editor and makes playlist-sync progress reflect actual snapshot changes.

## Fixed

- **Persisted file access:** Recognizes an existing persisted read/write document grant before attempting to reacquire permission or requesting the user to select the file again. This avoids treating an available grant as missing when a document provider reports incomplete write capabilities.
- **Playlist-sync progress:** Keeps the overlay labelled “Syncing playlist” throughout the synchronization operation and reports only unique song paths added to or removed from the committed snapshot. Folder-discovery counts are no longer presented as synchronized songs.

## Preserved

- Absolute filesystem paths remain the canonical identity for songs and file operations; document URIs remain access references.
- `MusicService` remains the playback authority. Folder discovery and playlist reconciliation remain separate stages; existing playback, playlist, folder-management, metadata, and locale behavior is otherwise unchanged.
- Minimum SDK remains Android 6.0 (API 23).
