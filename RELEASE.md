# Llama Music Player v2.0.4

**Release date:** December 16, 2026

## Overview

Version 2.0.4 refines transient-message timing so brief confirmations remain concise, ordinary feedback is easier to read, and longer instructions stay visible long enough to understand.

## Improved

- **Short toast duration:** Sets `LENGTH_SHORT` to 1000 ms for brief confirmations such as Repeat and Shuffle.
- **Normal toast duration:** Sets `LENGTH_NORMAL` to 2000 ms for ordinary feedback, including Sort, Scope, and Mode.
- **Long toast duration:** Sets `LENGTH_LONG` to 3000 ms for longer informational and directive messages, including Metadata Editor feedback.
- **Metadata action timing:** Delays actions that follow a long Metadata Editor toast until the full toast duration has elapsed, while keeping unrelated UI and request-cleanup delays unchanged.

## Preserved

- Existing toast presentation, localization, and lifecycle handling.
- Existing sort, playback-scope, repeat, shuffle, and metadata-editing behavior.
- MusicService remains the authority for playlist membership, favorite state, and playback.
