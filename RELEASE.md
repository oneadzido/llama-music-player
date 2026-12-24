# Llama Music Player v2.3.0

**Release date:** December 24, 2026

## Overview

Version 2.3.0 refines placeholder and insertion-cursor alignment in Playlist search and the Metadata Editor while preserving normal text entry and editing behavior.

## Changes

- **First-tap cursor visibility:** Reasserts the native insertion cursor after Android completes the field touch event, applying the same focus-aware behavior across all six single-line metadata fields and lyrics while retaining native editing and selection behavior.

- **Playlist search hint alignment:** Places the hint immediately after the cursor, with no additional gap, and maintains 1dp clearance from the inner right border. Overflow remains end-ellipsized within the available width, without centering the truncated text.
- **Metadata Editor single-line fields:** Keeps the Title, Artist, Album, Year, Genre, and Track hints visually centered while placing the empty-field cursor immediately before each hint with no additional gap. Restores the original centered text alignment when text is entered.
- **Metadata Editor lyrics placeholder:** Maintains no additional gap between the insertion cursor and the “No lyrics” hint, accounting for the cursor drawable width. Lyrics text positioning, multiline editing, and scrolling remain unchanged.

## Compatibility

Search query handling, available-width measurement, theme-derived hint colour, toolbar replacement, keyboard handling, metadata values, multiline lyrics editing, and playback behavior remain unchanged. No user data or library metadata format changes are introduced.
