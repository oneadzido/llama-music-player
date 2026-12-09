# Llama Music Player v1.8.6

**Release date:** December 09, 2026

## Overview

Version 1.8.6 applies one shared, per-host, per-destination guard to dialog presentation and activity launches. Dialog destinations and activity destinations have separate entries; opening one destination does not block another.

## Dialog destinations

- **Equalizer preset dialog:** acquires the `dialog:equalizer_preset` entry before presentation and releases it when the dialog is dismissed or presentation fails.
- **Playback Scope dialog:** uses the `dialog:playback_scope` entry and releases it when the dialog is dismissed.
- **Credits dialog:** uses the `dialog:credits` entry and releases it when the dialog is dismissed or presentation fails.
- **Theme dialog:** uses the `dialog:credits_theme` entry and releases it when the dialog is dismissed or presentation fails.
- **Language dialog:** uses the `dialog:credits_language` entry and releases it when the dialog is dismissed or presentation fails.

## Activity destinations

- **App activities:** Folder Manager, Playlist, Metadata Editor, Equalizer, and Music Player navigation/restart use destination-specific activity entries.
- **System activities:** the folder picker, audio picker, image picker, and battery-optimization request use separate system-activity entries.
- Activity launch entries are released on launch failure or when the launching host resumes.

## Preserved

- Existing click-debounce intervals remain as a separate tap-throttling layer; they do not own destination state.
- Dialog contents, selection callbacks, activity intents, request codes, navigation flags, and transition behavior remain intact.
- Action buttons that do not open a dialog or activity retain their existing action-specific behavior and in-flight protections.
