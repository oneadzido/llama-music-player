# Llama Music Player v1.8.6

**Release date:** December 09, 2026

## Overview

Version 1.8.6 coordinates single-instance handling for dialog and activity destinations while retaining each opener's existing debounce and destination-specific behavior.

## Implemented

- Adds a shared per-host, per-destination guard for dialog presentation and activity launches.
- Applies the guard to Playback Scope, Credits, Theme, Language, Folder Manager, Playlist, Metadata Editor, Equalizer, Music Player navigation and restart, and the system folder, audio, image, and battery-optimization activities.
- Routes the Equalizer preset dialog through the shared destination guard and releases its entry when the dialog is dismissed.
- Retains independent destination entries so one destination does not block another.

## Preserved

- Existing click debounce intervals, dialog contents, selection callbacks, activity intents, navigation flags, and transition animations.
- Existing action-button behavior outside dialog and activity opener paths.
