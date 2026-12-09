# Llama Music Player v1.8.7

**Release date:** December 09, 2026

## Overview

Version 1.8.7 keeps Loose Tracks available during Folder Manager updates, preserves paused playback while Equalizer pitch and speed values change, and clears stale album artwork whenever the player enters the no-song state.

## Fixed

- **Folder Manager:** Treats Loose Tracks as a valid library container when no SAF folders are selected. Folder Manager routes the update through the existing playlist scan instead of resetting the library and separately restoring loose-track records.
- **Equalizer:** Defers pitch and speed application while playback is paused. The service applies the latest stored values through its established resume path, without an Equalizer change resuming playback.
- **No Song state:** Clears the album-art carousel through its dedicated clear operation whenever the no-song state is applied, replacing the previous song and neighboring artwork with the themed placeholders.

## Preserved

- Existing SAF folder selection, permission handling, loose-track storage, and playlist scanning behavior outside the corrected update path.
- MusicService as the sole playback authority and the existing service-owned resume protocol.
- The three-slot album-art carousel, its themed placeholder rendering, and normal artwork loading when a song is loaded.
