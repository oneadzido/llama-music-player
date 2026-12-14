# Llama Music Player v1.9.6

**Release date:** December 14, 2026

## Overview

Version 1.9.6 keeps the cold-start player display pending until the last-song preview or an authoritative service state is available. Placeholder artwork and song information are shown only after initial restoration resolves to a no-song state.

## Fixed

- Prevents placeholder artwork from appearing while the initial playback window is pending.
- Keeps placeholder title and artist text hidden while the last-song preview or service restoration is pending.
- Shows the themed placeholder only after initial restoration resolves to an authoritative no-song state.

## Preserved

- Existing artwork decoding, cache handoff, and initial reveal animation.
- MusicService ownership of playback state and the authoritative playback window.
- Existing no-song presentation for permission denial and explicit library reset.
