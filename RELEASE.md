# Llama Music Player v1.9.7

**Release date:** December 15, 2026

## Overview

Version 1.9.7 restores the saved song and ordered playlist snapshot immediately during normal startup, then reconciles library changes in the background. It also prevents library discovery progress from appearing as incremental playlist population and keeps notification and player song presentation synchronized with final artwork resolution.

## Fixed

- Persists the service-owned full playlist as an ordered snapshot and restores it before background library reconciliation on normal startup and sticky restart.
- Reconciles database-backed library changes after the saved queue is already available, without clearing the restored playlist while synchronization runs.
- Keeps `PlaylistActivity` unchanged by individual library-discovery progress events; the visible queue updates from the completed service playlist publication.
- Retains the previous complete notification and media-session state while artwork for a changed song path is unresolved, then publishes the new metadata, artwork, and transport state together after a final artwork result.
- Holds the player carousel on the outgoing artwork while destination artwork is decoded. Automatic reveals and user swipe commits wait for a final decode result, and title and artist commit on the settle frame for the matching playback window.
- Allows a final no-art result to use the themed placeholder together with the corresponding song information; an unresolved decode is never treated as a no-art result.

## Preserved

- MusicService remains the sole authority for playback state.
- Genuine sticky-restart restoration, explicit Bluetooth resume behavior, and notification playback controls.
- Existing playback snapshot ownership, queue and scope behavior, and carousel transition model.
