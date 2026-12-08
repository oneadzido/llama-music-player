# Llama Music Player v1.8.5

**Release date:** December 08, 2026

## Overview

Version 1.8.5 applies one cursor and focus contract to the editable metadata fields and binds carousel artwork presentation to the adopted playback window.

## Implemented

- Applies focusability, touch focus, insertion-cursor visibility, and themed cursor color through one shared metadata-editor configuration, with the custom cursor drawable assigned to every editable field for title, artist, album, year, genre, track, and lyrics.
- Keeps file information read-only and keeps the metadata editor's view-mode fields non-focusable.
- Accepts artwork handoffs only for paths in the adopted playback window.
- Binds carousel slot decoding to the window generation and its previous, current, and next paths; callbacks from another generation do not populate the cache or trigger a reveal.
- Rejects out-of-order window publications using the service-generation high-water mark, including while the carousel window is empty.
- Keeps reveal targets aligned with the adopted current path, including an empty current path.
- Preserves the three-slot carousel, shared artwork cache, placeholder rendering, reveal, commit, and transport contracts.

## Preserved

- Metadata values, field order, validation, save handling, field scrolling, and read-only presentation.
- Playback-window ownership in MusicService, carousel transition timing, neighbour preloading, and placeholder fallback.
