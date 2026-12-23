# Llama Music Player v2.2.7

**Release date:** December 23, 2026

## Overview

Version 2.2.7 fixes playback handoff when the active playback scope changes at or immediately after a song completes. Completion state and playback intent are retained long enough for the service to resolve the next eligible track in the newly selected scope.

## Changes

- **Queued completion callback:** Retains the active player generation when its completion callback is already posted to the main thread, allowing it to resolve against the newly committed scope.
- **Paused-player generation:** Retains the listener generation when a scope changes while an existing player is `PAUSED` or `READY` and remains the active player. Resuming that player can therefore still deliver its completion callback; replacement and teardown continue to advance generation normally.
- **Completed-song scope handoff:** Preserves the completed state when end-of-queue handling rewinds the paused player, allowing a later scope change to advance to a newly eligible successor.
- **Playback intent:** Carries the completed session's play-or-pause intent through deferred scope reconciliation, including when the completed song is not a member of the new scope.
- **Explicit replay and seek:** Cancels the deferred completion handoff when the user explicitly resumes or seeks.

## Compatibility

MediaPlayer completion remains authoritative. The service-owned full, scoped, and current playlist projections, repeat and shuffle behavior, Grace Period handling, and empty-scope recovery remain intact. No user data or library metadata format changes are introduced.
