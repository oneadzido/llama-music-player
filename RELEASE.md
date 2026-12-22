# Llama Music Player v2.2.4

**Release date:** December 22, 2026

## Overview

Version 2.2.4 gives playlist search a dedicated owner and presents the existing themed search controls in a floating window in landscape, avoiding the compressed inline search layout while retaining the portrait presentation.

## Changes

- **Playlist search:** Moves search controls, query state, matching, clear and submit actions, keyboard behavior, and themed presentation into `SearchHelper`.
- **Landscape search:** Reuses the same themed search bar in a floating window while the keyboard is active. The inline search bar is restored when returning to portrait.

## Compatibility

The service-owned current playlist remains authoritative. `PlaylistActivity` retains adapter updates, sorting, and playback-focus responsibilities. Edge-to-edge immersive layout, existing search fields, and portrait search behavior remain intact.
