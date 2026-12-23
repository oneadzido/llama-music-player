# Llama Music Player v2.2.4

**Release date:** December 22, 2026

## Overview

Version 2.2.4 gives playlist search a dedicated owner and adapts the themed search layout to the available Activity window, preventing compression in constrained layouts while preserving the normal toolbar in unconstrained layouts.

## Changes

- **Playlist search:** Moves search controls, query state, matching, clear and submit actions, keyboard behavior, and themed presentation into `SearchHelper`.
- **Adaptive search layout:** In compact landscape and constrained multi-window layouts, the normal toolbar is hidden while search is open and the themed search field takes its top position. The toolbar returns when search closes. In unconstrained layouts, the toolbar remains visible above the inline search field. The themed field requests only the Android soft keyboard; fullscreen IME extract UI is disabled so the themed field remains the sole search interface.

## Compatibility

The service-owned current playlist remains authoritative. `PlaylistActivity` retains adapter updates, sorting, and playback-focus responsibilities. Edge-to-edge immersive layout, service-owned playlist filtering, and portrait search behavior remain intact. Window-mode detection uses the measured Activity window and is held stable while the keyboard is open.
