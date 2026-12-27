# Llama Music Player v2.3.1

**Release date:** December 27, 2026

## Overview

Version 2.3.1 modernizes Android activity, permission, back-navigation, display, and window APIs while preserving the established playback architecture and absolute filesystem-path identity.

## Changes

- **Activity results and permissions:** Replaces deprecated activity-result and permission callbacks with lifecycle-registered AndroidX Activity Result launchers. Existing document-picker grants, gallery selection, battery-optimization handling, and permission outcomes retain their existing processing paths.
- **Back navigation:** Routes system back actions through `OnBackPressedDispatcher` while preserving each screen's existing exit and navigation behavior.
- **Edge-to-edge windows:** Centralizes activity and full-screen dialog system-bar configuration and safe-inset handling in `WindowHelper`.
- **Display orientation:** Uses the current display and display-mode APIs instead of deprecated default-display metrics calls.
- **Parcelable compatibility:** Uses `IntentCompat` for typed parcelable retrieval across supported Android versions.
- **Playlist adapter bridge:** Removes obsolete deprecation markers from the adapter-position bridge methods while retaining their compatibility behavior.
- **SAF song identity:** A selected document is associated with an existing song only when its path resolves from the selected URI or the database contains that exact URI association. Filename and file-size similarity are not treated as proof of identity.
- **Folder identity:** Uses the shared resolver for primary and removable storage, enforces directory boundaries, and skips scans when a folder's filesystem path cannot be resolved instead of falling back to an ambiguous folder-name search.
- **MediaStore folder queries:** Escapes literal `LIKE` wildcard characters in folder paths.
- **File-change cache:** Records the filesystem modification timestamp and file size consistently.

## Preserved

- Absolute filesystem paths remain the canonical song identity for playback, library membership, and file operations. The legacy MediaStore path column remains in use where required for that identity.
- MusicService remains the playback authority, and existing library, playlist, folder, and metadata workflows remain in place.
- Existing locale resources and translations are unchanged.
- Minimum SDK remains Android 6.0 (API 23).


## Compatibility fallbacks

The remaining deprecated platform calls are limited to cases where replacing them would remove supported behavior or break older Android versions:

- `MediaStore.Audio.Media.DATA` remains the filesystem-path identity used by playback, folder membership, and file operations.
- Legacy audio-focus and notification-builder paths remain for Android versions below API 26.
- System-bar color setters remain behind an API 35 guard for Android versions that do not enforce edge-to-edge windows.
- The Bluetooth A2DP state query remains because the connected-device list does not preserve the route-state check used at the disconnect event boundary.
