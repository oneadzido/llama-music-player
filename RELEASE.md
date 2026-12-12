# Llama Music Player v1.8.9

**Release date:** December 12, 2026

## Overview

Version 1.8.9 publishes playback identity, metadata, timing, transport state, and carousel identity as one immutable service snapshot identified by service instance, generation, and revision. MusicPlayer and AlbumArtCarousel render the same accepted publication, while equalizer session lifecycle and playback-parameter decisions remain coordinated by MusicService.

## Fixed

- **Playback snapshot:** Adds immutable `PlaybackSnapshot` with display-song identity and metadata, current and target paths, play intent and actual play state, timing, favorite state, repeat and shuffle settings, scope identity, audio-session identity, and the matching `PlaybackWindow`, all ordered by service epoch, generation, and revision.
- **Player and carousel synchronization:** Uses the same snapshot builder for direct synchronization and `UPDATE_PLAYER` broadcasts. MusicPlayer updates transport and seek/timing state immediately and commits title and artist on the carousel's settle frame from one accepted service epoch, generation, and revision; AlbumArtCarousel adopts the matching window.
- **Service lifecycle ordering:** Identifies each MusicService instance with a service epoch, so a recreated service can publish fresh state when its local counters restart, while delayed messages and artwork completions from the previous instance remain stale.
- **Preparing state:** Keeps the target song as the display identity while zeroing position and duration and disabling seeking until preparation completes. Play/Pause reflects the service's play intent.
- **Lifecycle reconciliation:** Continues reading service snapshots during seeks and carousel transitions; position writes pause during those interactions without suspending state discovery.
- **Display timing:** Removes the outgoing-song metadata write after a play request and the outgoing-song duration fallback from the periodic time display.
- **Favorite actions:** Resolves Music Player favorite changes against the displayed song path during a transition.
- **Equalizer session ownership:** Routes audio-session attachment and release through MusicService's serialized player worker. EqualizerActivity requests service-side attachment and does not attach native effects itself; the service publishes the no-session state when playback returns to idle.
- **Playback parameters:** Makes the service state visible to the player worker so tempo and pitch application evaluates the current playback state.
- **Empty display state:** Keeps the service's empty display identity authoritative; MusicPlayer no longer publishes a synthetic player update of its own.

## Preserved

- MusicService as the playback authority, the existing Java/MediaPlayer state machine, the dedicated player HandlerThread, and established playback command/event pathways.
- Existing playback generations, queue, scope, grace-period, resume, and notification behavior outside the coordinated display and equalizer paths.
- Existing carousel slots, transition timing, deferred commits, artwork cache, decode invalidation, and placeholder behavior.
- Equalizer presets, bands, bass boost, surround, pitch, speed, and persisted settings.
