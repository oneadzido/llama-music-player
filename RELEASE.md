# Llama Music Player v2.0.3

**Release date:** December 16, 2026

## Overview

Version 2.0.3 preserves the user's playlist position when changing a song's favorite state.

## Improved

- **Favorite interaction scroll stability:** Keeps the same visible song and its pixel offset in place when a favorite change causes playlist membership or ordering to change.
- **Playback focus coordination:** Prevents automatic current-song focusing from overriding the user's playlist position during the favorite update, while allowing normal automatic focus to resume afterward.

## Preserved

- Favorite changes are committed immediately through MusicService.
- MusicService remains the authority for playlist membership, favorite state, and playback.
- Existing playlist sorting, playback-scope behavior, and user-initiated scrolling.
