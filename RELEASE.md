# Llama Music Player v2.3.0

**Release date:** December 24, 2026

## Overview

Version 2.3.0 refines placeholder alignment in Playlist search and the Metadata Editor, keeping hint spacing independent from the editable text and cursor position.

## Changes

- **Playlist search hint alignment:** Anchors the hint text 1dp after the cursor and retains the 2dp clearance at the inner right border. Overflow remains end-ellipsized within the available width instead of centering the truncated text.
- **Metadata Editor lyrics placeholder:** Adds a 1dp leading inset to the “No lyrics” hint only. The lyrics content, insertion cursor, multiline editing, and scrolling retain their existing layout behavior.

## Compatibility

Search query handling, available-width measurement, theme-derived hint colour, toolbar replacement, keyboard handling, metadata values, multiline lyrics editing, and playback behavior remain unchanged. No user data or library metadata format changes are introduced.
