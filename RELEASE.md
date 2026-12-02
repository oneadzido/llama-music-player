# Llama Music Player v1.8.1

**Release date:** December 2, 2026

## Overview

Version 1.8.1 makes the player layout adaptive without re-parenting views and makes Next/Previous sync instantly from the service instead of depending on activity recreation or on a broadcast surviving power management.

## Fixed

- The ConstraintLayout chain is the layout for every window. Album-art sizing only sets the art cap (300dp full, 180dp shrunk) and hides the art below 400dp window height; the song-info layout no longer moves anything.
- The runtime re-parenting that dropped views on rotation and split-screen is deleted: `setSongInfoDocked()` and the docking fields and constants are gone, and no view is ever re-parented.
- Next/Previous dispatch starts the transition-resync watchdog, which re-asks the service for its state at 0/250/500ms and pulls the state directly on the last tick, stopping early when a newer-generation update commits. Teardown cancels the watchdog and clears the pending-update queue.
- The Next/Previous debounce drops from 500ms to 250ms, and the pending-update slot becomes a FIFO queue, so a service commit can no longer overwrite a queued transport refresh.
- The timer row hides, with its gap closing, when the seek-bar section cannot show it in full, and both return when space returns.
- Method-level Javadoc coverage is complete across Music Player and ToastManager: every method now carries a Javadoc.

## Preserved

- Existing playback and transition architecture, playlist and sorting behavior, equalizer processing, metadata editing and its recovery path, folder-based library behavior, album art, and localization.
- The 1.8.0 toolchain (Android Gradle Plugin 9.5.0, Gradle 9.6.0) and API 37 compile and target SDK.
- Minimum supported Android version remains API 23.