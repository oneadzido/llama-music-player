# Llama Music Player v1.8.1

**Release date:** December 3, 2026

## Overview

Version 1.8.1 focuses on a truly adaptive Music Player interface and immediate playback-state presentation. It refines compact and wide-window layouts, redesigns the toast lane around available space, and ensures Next/Previous publishes the selected track before asynchronous media preparation completes. The release retains the SDK 37 platform configuration and the reliability work introduced in 1.8.0.

## Fixed

- Transport controls remain grouped as a centred cluster with fixed spacing; surplus horizontal room is left at the outer edges.
- Album-art sizing is constrained by the available window width while retaining the existing height-based full, reduced, and hidden states.
- The stacked Music Player toast lane uses a 48dp reservation and measured placement between the transport controls and bottom actions, preserving more room for the seek bar and timer on compact portrait screens.
- Next/Previous publishes the new PREPARING playback snapshot immediately, allowing the carousel and song information to follow the selected track before asynchronous media preparation completes.

## Preserved

- Service-owned playback state machine, generation tracking, and final prepare-completion update.
- Existing carousel transitions and asynchronous album-art decoding.
- Playback, playlist, sorting, equalizer, metadata editing, folder selection, and localization behavior.
- Non-player toast positioning fallback and unrelated Activity behavior.
- Android Gradle Plugin 9.5.0, Gradle 9.6.0, compileSdk/targetSdk 37, and minimum supported Android API 23.