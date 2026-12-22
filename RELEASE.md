# Llama Music Player v2.2.4

**Release date:** December 22, 2026

## Overview

Version 2.2.4 gives playlist search a dedicated owner and uses Android's native search dialog in constrained landscape layouts, avoiding the compressed inline search layout while retaining the themed search bar after dismissal.

## Changes

- **Playlist search:** Moves search controls, query state, matching, clear and submit actions, keyboard behavior, and themed presentation into `SearchHelper`.
- **Landscape search:** Opens Android's native search dialog directly from the search button, with the system managing keyboard focus. The submitted query filters the service-owned playlist, and the themed search bar returns when the dialog is dismissed.

## Compatibility

The service-owned current playlist remains authoritative. `PlaylistActivity` retains adapter updates, sorting, and playback-focus responsibilities. Edge-to-edge immersive layout, existing search fields, and portrait search behavior remain intact.
