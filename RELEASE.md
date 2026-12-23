# Llama Music Player v2.2.8

**Release date:** December 23, 2026

## Overview

Version 2.2.8 prevents provisional carousel artwork from appearing during a Grace Period scope handoff. The service publishes no neighbour paths for an out-of-scope display song, and the carousel reveals the actual committed replacement directly while retaining already-rendered outgoing artwork.

## Changes

- **Grace Period carousel window:** Stops deriving previous and next artwork destinations from a song that is no longer a member of the active scope. The scoped peek helpers retain their existing transport fallback behavior; only the carousel publication omits invalid neighbours.
- **Committed-target transition:** Uses the full-slot commit only when the incoming song is the actual neighbour in the previously published window. A scope handoff to a different resolved target uses the existing artwork-gated reveal, so the first song in the new scope cannot flash before the actual target.
- **Outgoing artwork continuity:** Retains already-rendered neighbour images locally in the carousel while the same Grace Period song remains displayed. Unresolved slots remain hidden rather than receiving placeholders. Retained images are presentation-only.

## Compatibility

`PlaybackSnapshot` and `PlaybackWindow` remain immutable and unchanged in structure. `MusicService` remains the sole playback and queue authority. Grace Period playback, successor resolution, generation handling, repeat and shuffle behavior, and artwork decode gating remain intact. No user data or library metadata format changes are introduced.
