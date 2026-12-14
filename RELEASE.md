# Llama Music Player v1.9.2

**Release date:** December 14, 2026

## Overview

Version 1.9.2 commits staged playlist favorite changes before sorting, preventing a sort from rebuilding the service playlist with outdated favorite flags.

## Fixed

- Flushes pending favorite changes to `MusicService` before submitting a playlist sort, so the service rebuilds its playlist using the latest favorite values.

## Preserved

- Current and target Grace Period Songs remain eligible for playback continuity without changing their actual favorite status or active-scope membership.
- If removing the currently playing song from Favorites leaves the scope empty, the current song is allowed to finish before the service enters its empty-scope state.
- Existing favorite persistence, service-owned playlist projections, path-based playback identity, and sort execution flow.
