# Llama Music Player v1.9.0

**Release date:** December 12, 2026

## Overview

Version 1.9.0 keeps the library, database, playback queue, and storage notifications aligned with the files currently available on the device. Imported-folder songs and loose tracks have distinct ownership, and the service receives a reconciled playlist after storage changes.

## Fixed

- Removes missing songs from the imported and loose-track collections, including the active service playlist after a successful reconciliation.
- Removes a loose-track database record when the same file is discovered in an imported folder.
- Commits imported and loose-track membership changes atomically after a complete scan; an empty successful scan clears obsolete imported entries, while an incomplete scan retains the last committed library. A requested loose-track clear commits with the scan.
- Observes MediaStore audio-item changes only, coalesces bursts, and rate-limits silent reconciliation. Non-audio writes and broad document-tree notifications do not trigger scans; PlaylistManager alone publishes the committed library/display refresh.
- Checks playback targets before preparation and requests reconciliation when a file is unavailable.
- Serializes database-backed library refreshes and rejects stale asynchronous results.
- Avoids displaying metadata progress when no songs require metadata work and advances progress by processed songs even when no embedded genre is available.
- Supports left, right, up, and down cursor navigation in the metadata editor's lyrics field.
- Includes valid Loose Tracks records in Playback Scope dialog counts, while counting each file path once and respecting imported-folder ownership.

## Preserved

- MusicService as the playback authority and the existing Java/MediaPlayer state machine.
- Playback scopes, grace-period behavior, queue ordering, shuffle history, favorites, and loose-track playback when no imported folders are selected.
- Existing storage permissions, database schema, metadata editing, and album-art behavior.
