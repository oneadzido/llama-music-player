# Llama Music Player v2.0.6

**Release date:** December 16, 2026

## Overview

Version 2.0.6 improves startup feedback by keeping the playlist-sync message localized and presenting it only after the player initialization message has finished dismissing.

## Fixed

- **Initial playlist-sync localization:** Resolves the startup “Syncing playlist” overlay message through LanguageManager's selected app locale rather than the service's system-locale resources.
- **Startup message handoff:** The “Syncing playlist” overlay waits for “Just a moment” to be dismissed, including its fade-out, before taking over the player toast lane.

## Preserved

- Player readiness remains the authority for dismissing “Just a moment”.
- Initial playlist refresh continues independently and retains its existing completion and failure handling.
- Existing startup restoration timing, overlay ownership, and completion/failure dismissal paths.
- MusicService remains the authority for playlist membership and playback state.
