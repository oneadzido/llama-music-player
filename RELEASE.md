# Llama Music Player v2.1.9

**Release date:** December 20, 2026

## Overview

Version 2.1.9 strengthens application-internal event delivery, reduces redundant seek operations, and corrects the playlist refresh event emitted after genre loading.

## Changes

- **Internal broadcast isolation:** Requires the app's signature-level permission for internal broadcast senders and receivers on all supported Android versions, applies non-exported receiver registration on Android 13 and later, and scopes outgoing internal broadcasts to the app package.
- **Seek communication:** Keeps intermediate SeekBar drag updates local to the player UI and sends one final seek request when the user releases the control, avoiding redundant MediaPlayer operations and playback-state publications.
- **Genre-completion playlist refresh:** Aligns the playlist refresh action emitted by `PlaylistManager` with the action consumed by `BroadcastTranslator` and `PlaylistActivity`.

## Compatibility

`MusicService` remains the playback authority. Existing Binder communication, EventBus delivery, playback snapshots, service-thread serialization, three-tier playlist behavior, and seek handling during preparation remain in place.
