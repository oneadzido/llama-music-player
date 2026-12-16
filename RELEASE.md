# Llama Music Player v2.0.2

**Release date:** December 16, 2026

## Overview

Version 2.0.2 makes the initial startup playlist restoration visible until the refreshed playlist has been published.

## Improved

- **Initial playlist restoration feedback:** Displays the persistent, localized “Syncing playlist” overlay while MusicService reads and publishes the initial library playlist.
- **Completion handling:** Hides the restoration overlay after playlist publication, or when the refresh fails, is superseded, or cannot be scheduled.

## Preserved

- MusicService remains the authority for playlist membership and playback state.
- The saved playlist snapshot and last-song restoration remain available immediately while background library reconciliation runs.
- Existing folder synchronization, progress overlays, and three-tier playlist behavior.
