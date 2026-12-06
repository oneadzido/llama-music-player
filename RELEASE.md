# Llama Music Player v1.8.3

**Release date:** December 06, 2026

## Overview

Version 1.8.3 fixes incoming-file playback across Playback Scopes. Explicitly requested songs are resolved against a refreshed library snapshot even when they already exist in the library and therefore have no Loose Tracks entry. Songs excluded by the active Playback Scope enter the Current Playlist through the existing Grace Period inclusion path, allowing normal playback and next evaluation without changing the scope.

## Fixed

- Refreshed the normal library playlist after an incoming song is requested when that song already exists in the library, allowing the service to resolve paths missing from its current playlist snapshot.
- Prepared incoming artwork for both existing library songs and newly added Loose Tracks.
- Added the pending incoming song to the Current Playlist when it is excluded by Playback Scope, reusing the existing Grace Period inclusion path.
- Reconciled pending incoming requests after same-order playlist refreshes so the pending path can resolve even when the full playlist order is unchanged.
- Kept duplicate prevention path-based; existing library songs are not inserted again as Loose Tracks.

## Preserved

- Playback Scope definition and persistence are unchanged.
- Existing next-evaluation logic remains responsible for deciding whether a Grace Period Song stays in the Current Playlist.
- In-scope Loose Tracks retain their normal path.
