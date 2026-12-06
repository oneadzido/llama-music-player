# Llama Music Player v1.8.2

**Release date:** December 06, 2026

## Overview

Version 1.8.2 unifies the top-bar layout contract across supporting Activities and all five Dialogs. Action buttons and titles now share the same `LayoutHelper` implementation, with consistent sizing, spacing, and centered title handling.

## Changed

- Renamed the shared top-bar dimensions and title-layout API in `LayoutHelper` to remove dialog-only naming.
- Merged Activity and Dialog top-bar action-button layout into one shared helper.
- Applied the shared top-bar title handler to Folder Manager, Playlist, Equalizer, and Metadata Editor.
- Standardized top-bar action buttons at 84dp minimum width and 36dp height, with 12dp horizontal and 4dp vertical padding and zero outer margins.
- Kept second-row Scope, Sort, Language, and section-header controls on their separate header-button layout contract.
- Added an idempotency guard so the centered-title ellipsize watcher is not attached more than once.

## Preserved

- Music Player and its layout remain untouched.
- ThemeHelper, `importFolderButton`, insets, and existing dimension resources remain untouched.
- Dialog-specific content and behavior, and second-row header-control sizing, remain separate from top-bar handling.
