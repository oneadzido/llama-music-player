# Llama Music Player v2.3.2

**Release date:** December 27, 2026

## Overview

Version 2.3.2 improves playback gesture behavior at the volume limits.

## Changes

- **Resume feedback:** Shows the volume toast when the upward playback gesture resumes playback from zero volume.
- **Pause at minimum volume:** Pressing volume down or dragging the volume gesture downward at zero volume pauses active playback, including when the volume was set to zero outside the app.

## Preserved

- `MusicService` remains the playback authority; volume-boundary actions continue through the existing playback command paths.
- The existing volume-up behavior at maximum volume, system volume controls, and playback gesture handling remain in place.
- Existing playlist, library, folder-management, metadata-editing, and locale behavior is unchanged.
- Minimum SDK remains Android 6.0 (API 23).
