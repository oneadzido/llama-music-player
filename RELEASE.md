# Llama Music Player v1.9.8

**Release date:** December 15, 2026

## Overview

Version 1.9.8 keeps the displayed playback position stable when playback is paused and keeps the elapsed and total-time labels synchronized with the seek bar's enabled state.

## Fixed

- Prevents an immediate transport refresh from redrawing an older `PLAYING` snapshot after a pause request; the player waits for the service's authoritative `PAUSED` publication.
- Prevents periodic UI progress updates and in-flight MediaPlayer position reads from overwriting the position committed when the service enters `PAUSED`.
- Applies the seek bar's disabled color to both elapsed and total-time labels whenever seeking is unavailable.

## Preserved

- MusicService remains the sole authority for playback state and position.
- Normal live progress updates continue while playback is `PLAYING`.
- Existing seek commands, pause/resume behavior, and timer layout.
