# Llama Music Player v2.0.5

**Release date:** December 16, 2026

## Fixed

- **Playback-scope confirmation:** Displays the localized scope-applied toast through ToastManager's currently resumed activity, avoiding a failed Activity type check on the dialog's wrapped context.

## Preserved

- Scope application, commit timing, dismissal behavior, and the 2-second normal toast duration.
- MusicService remains the authority for playlist membership, favorite state, and playback.
