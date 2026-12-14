# Llama Music Player v1.9.3

**Release date:** December 14, 2026

## Overview

Version 1.9.3 keeps the player initialization message visible until the service restores the last song to a usable playback state or confirms that no song can be restored. It also standardizes English error wording and updates the Credits dialog version display.

## Fixed

- Displays the existing “Just a moment” message after runtime permissions and the battery-optimization request are resolved, keeping it visible until the service publishes `READY`, `PAUSED`, or `PLAYING`, or confirms the completed no-song `IDLE` state.
- Defers player restoration while the battery-optimization system request is open. Accepting or declining the request allows initialization to continue.
- Standardizes library-load and service-start errors on the full phrase “Could not”.

## Preserved

- MusicService remains the authority for playback readiness and the restored song state.
- The no-song startup result is distinguished from the service's initial, unresolved `IDLE` state.
- Existing permission checks, battery-exemption request behavior, last-song restoration, and playback-state transitions.
