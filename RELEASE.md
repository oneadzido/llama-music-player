# Llama Music Player v2.0.6

**Release date:** December 16, 2026

## Fixed

- **Initial playlist-sync localization:** Resolves the startup “Syncing playlist” overlay message through LanguageManager's currently selected app locale instead of the service's system-locale resources.

## Preserved

- The initial playlist restoration overlay remains visible for the same operation lifecycle and is dismissed through the existing completion and failure paths.
- MusicService remains the authority for playlist membership and playback state.
