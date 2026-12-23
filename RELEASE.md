# Llama Music Player v2.2.5

**Release date:** December 23, 2026

## Overview

Version 2.2.5 makes the themed Playlist search bar consistently replace the normal toolbar whenever search is active, regardless of orientation or window size.

## Changes

- **Consistent Playlist search:** The themed search bar takes the toolbar position in ordinary, landscape, and split-screen layouts. Closing search restores the normal toolbar.
- **Consistent layout footprint:** The search bar uses the same overall vertical space as the toolbar, eliminating separate constrained and unconstrained presentation modes.
- **Clear control:** A non-empty query is cleared on the first tap; tapping again with an empty field closes search.

## Compatibility

The themed in-app search field remains the only search interface; Android supplies the soft keyboard without fullscreen extract UI. The existing single-instance guard, service-owned playlist filtering, metadata matching, sorting, adapter updates, playback focus, and edge-to-edge immersive layout remain intact.
