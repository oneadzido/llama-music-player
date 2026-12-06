# Llama Music Player v1.8.3

**Release date:** December 06, 2026

## Overview

Version 1.8.3 fixes the out-of-scope Loose Track handoff. A requested incoming song that is present in the full playlist but excluded by the active Playback Scope is included in the Current Playlist through the existing Grace Period inclusion path, allowing the playback state machine to resolve and play it.

## Fixed

- Added the pending incoming Loose Track to the Current Playlist when it is not already present, reusing the existing Grace Period inclusion pattern.
- Reconciled pending incoming requests after same-order playlist refreshes so the pending path can resolve even when the full playlist order is unchanged.
- Kept duplicate prevention path-based.

## Preserved

- Playback Scope definition and persistence are unchanged.
- Existing next-evaluation logic remains responsible for deciding whether a Grace Period Song stays in the Current Playlist.
- In-scope Loose Tracks retain their normal path.
