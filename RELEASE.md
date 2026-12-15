# Llama Music Player v1.9.9

**Release date:** December 15, 2026

## Overview

Version 1.9.9 makes background playlist synchronization visible to the user while preserving the existing service-owned playlist presentation.

## Improved

- Displays the localized “Syncing playlist” toast when playlist synchronization begins, including Folder Manager scans, silent background scans, loose-track updates, and identified storage reconciliation.
- Communicates storage-observer reconciliation even when it is initiated independently of Folder Manager.
- Disables the Metadata Editor UPDATE button immediately on tap and keeps it disabled through the write, restoring it after completion or when no changes are present.

## Preserved

- MusicService remains the authority for the active playlist and playback state.
- PlaylistActivity ignores individual library-discovery progress events and updates from the completed service playlist publication.
- Existing folder-scan progress overlays, storage reconciliation, scan throttling, and three-tier playlist behavior.
