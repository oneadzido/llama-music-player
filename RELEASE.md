# Llama Music Player v1.9.0

**Release date:** December 12, 2026

## Overview

Version 1.9.0 keeps the library, database, playback queue, and storage notifications aligned with the files currently available on the device. Incoming songs are validated by the playback engine before new library admission, and saved playback restoration runs independently of full-library loading. Imported-folder songs and loose tracks have distinct ownership, and the service receives a reconciled playlist after storage changes.

## Fixed

- Removes missing songs from the imported and loose-track collections, including the active service playlist after a successful reconciliation.
- Removes a loose-track database record when the same file is discovered in an imported folder.
- Commits imported and loose-track membership changes atomically after a complete scan; an empty successful scan clears obsolete imported entries, while an incomplete scan retains the last committed library. A requested loose-track clear commits with the scan.
- Observes MediaStore audio-item changes only, coalesces bursts, and rate-limits silent reconciliation. Non-audio writes and broad document-tree notifications do not trigger scans; PlaylistManager alone publishes the committed library/display refresh.
- Removes missing files detected by Playlist Activity from the visible and service playlists immediately, including pending targets, and resolves the next surviving song by path identity.
- Resolves and prepares the saved playback song on a dedicated worker before the full library load completes, then merges the full library without restarting that song.
- Validates incoming songs through MediaPlayer before persisting new Loose Tracks entries; failed incoming preparations do not enter the library or remain in the service queue.
- Serializes database-backed library refreshes and rejects stale asynchronous results.
- Avoids displaying metadata progress when no songs require metadata work and advances progress by processed songs even when no embedded genre is available.
- Supports left, right, up, and down cursor navigation in the metadata editor's lyrics field.
- Includes valid Loose Tracks records in Playback Scope dialog counts, while counting each file path once and respecting imported-folder ownership.

## Preserved

- MusicService as the playback authority and the existing Java/MediaPlayer state machine.
- Existing `canPlay`-based transport-control enablement and Play/Pause icon theming.
- Playback scopes, grace-period behavior, queue ordering, shuffle history, favorites, and loose-track playback when no imported folders are selected.
- Existing storage permissions, database schema, metadata editing, and album-art behavior.
