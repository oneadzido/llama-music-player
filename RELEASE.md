# Llama Music Player v2.3.5

**Release date:** December 29, 2026

## Overview

Version 2.3.5 restores distinct Folder Manager search feedback, reports the committed song-change count during automatic synchronization, and defers genre metadata progress until playlist synchronization confirmation has finished displaying.

## Fixed

- **Metadata-loading feedback:** Delays the “Loading metadata” progress overlay until the “Playlist synced” toast has disappeared, followed by a 500 ms transition gap. Metadata processing continues during the delay, and the pending overlay is cancelled if processing finishes first.
- **Folder Manager update progress:** Restores “Searching folders • X songs found” for user-triggered folder updates. Automatic service synchronization continues to use the shared “Syncing playlist” message, with one shared “Playlist synced” completion message.
- **Automatic synchronization count:** Displays the number of songs actually changed in the committed library snapshot alongside “Syncing playlist” during automatic storage reconciliation. Files scanned or cache-loaded are not counted as synced songs.

## Preserved

- Genre extraction, playlist synchronization, and their completion behavior remain unchanged; only progress feedback presentation is adjusted.
- Existing playback, playlist, folder-management, metadata, and locale behavior is otherwise unchanged.

