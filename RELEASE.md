# Llama Music Player v1.9.0

**Release date:** December 12, 2026

## Overview

Version 1.9.0 hands incoming songs directly to the playback service, restores the saved song independently of full-library loading, returns to the active playback scope when an incoming request cannot play, and keeps playlist reconciliation tied to stable song paths during asynchronous playback transitions.

## Fixed

- Validates an incoming song through the normal MediaPlayer prepare-and-start path before creating a new Loose Tracks record. A failed incoming attempt leaves no new library record or temporary queue entry.
- When an incoming request fails before a previous song is established, restores the saved song or the first readable song in the active playback scope. The empty-player state is published only after the resolved scope is confirmed to contain no playable songs.
- Resolves and prepares the saved playback song on a dedicated restore worker, then merges the full library without displacing the active song or prepare.
- Resolves in-flight prepare and start callbacks against the song path in the current playlist, so a playlist replacement cannot commit an obsolete numeric index.
- Observes changes in committed SAF document trees as well as MediaStore audio changes. Selecting a folder only stores its permission; the new tree is registered for observation after the user completes Folder Manager Update.
- Keeps committed folder scanning, storage-observer registration, and genre enrichment independent of the Folder Manager Activity lifecycle. Late progress and completion callbacks cannot dereference a destroyed Activity or terminate the app process.
- Limits automatic storage-observer scans to one per two minutes and treats changes received during an active scan as covered by that scan.
