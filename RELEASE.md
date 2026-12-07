# Llama Music Player v1.8.3

**Release date:** December 07, 2026

## Overview

Version 1.8.3 fixes incoming-file playback across Playback Scopes. Explicitly requested songs are resolved against a refreshed library snapshot even when they already exist in the library and therefore have no Loose Tracks entry. Songs excluded by the active Playback Scope enter the Current Playlist through the existing Grace Period inclusion path, allowing normal playback and next evaluation without changing the scope.

## Fixed

- Refreshed the normal library playlist after an incoming song is requested when that song already exists in the library, allowing the service to resolve paths missing from its current playlist snapshot.
- Prepared incoming artwork for both existing library songs and newly added Loose Tracks.
- Added the pending incoming song to the Current Playlist when it is excluded by Playback Scope, reusing the existing Grace Period inclusion path.
- Reconciled pending incoming requests after same-order playlist refreshes so the pending path can resolve even when the full playlist order is unchanged.
- Prevented the empty-scope no-song UI from replacing a valid incoming Grace Period song; the placeholder state remains reserved for a genuinely empty player.
- Ensured an explicit incoming request takes precedence over a pending cold-start preserved-pause restore, including an asynchronous restore load or an already-running restore prepare.
- Kept duplicate prevention path-based; existing library songs are not inserted again as Loose Tracks.
- Resolved Grace Period completion using successor paths from the existing Current Playlist, retaining the first candidate that survives the newly active Playback Scope. If none survives, playback falls back to the first song in a non-empty scope.
- Preserved the original successor chain through consecutive scope changes while the current song remains in its Grace Period.
- Refreshed Playlist Activity for null-song updates and removed the completed Grace Period row from Current Playlist after the successor commits.
- When natural completion leaves the active scope empty, retained the completed song path and marked the recoverable empty-scope state. Applying a later non-empty scope restores the retained path when it survives, or prepares the first song in the new scope when it does not.

## Preserved

- Playback Scope definition and persistence are unchanged.
- Existing next-evaluation logic remains responsible for deciding whether a Grace Period Song stays in the Current Playlist.
- Genuine empty-scope/no-song presentation and ordinary cold-start restoration remain unchanged when no incoming request is pending.
- In-scope Loose Tracks retain their normal path.
