# Llama Music Player v2.0.7

**Release date:** December 16, 2026

## Overview

Version 2.0.7 keeps active startup synchronization feedback in the selected app language, adds a truthful synced-song count during initialization, and gives Metadata Editor users the full long-toast duration to read the UPDATE instruction after a write grant is confirmed, before the keyboard appears.

## Fixed

- **Live startup localization:** Re-resolves the active playlist-sync overlay when the app language changes, without leaving the previous language's text attached to the persistent overlay.
- **Initialization progress:** Reuses the established “Syncing playlist • X songs synced” wording and translations, updating the count as readable library entries are incorporated.
- **Metadata Editor permission feedback:** Shows “Please tap UPDATE to save changes” immediately after confirming write permission, before requesting focus or displaying the keyboard. Files that still need permission continue to receive the appropriate access instruction.
- **Post-grant message timing:** Keeps the UPDATE instruction visible for the full long-toast duration, plus a short handoff buffer, before showing the keyboard after SAF permission is granted.

## Preserved

- The startup library refresh continues independently of its progress overlay and retains its existing completion and failure handling.
- The player initialization message still dismisses normally before startup synchronization feedback takes over.
- Metadata writes continue to use the selected file's existing SAF URI and write-permission checks.
- MusicService remains the authority for playlist membership and playback state.
