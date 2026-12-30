# Llama Music Player v2.3.6

**Release date:** December 30, 2026

## Overview

Version 2.3.6 moves Metadata Editor write-permission and stored-URI resolution for MODIFY to the background metadata executor, with visible progress feedback and protection against overlapping attempts.

## Fixed

- **Metadata Editor responsiveness:** Resolves the selected or stored writable URI and persists its mapping off the main thread when MODIFY is tapped. Displays a localized wait toast and progress overlay during resolution, prevents overlapping attempts, and returns to the existing edit or SAF selection flow when resolution completes.

## Preserved

- The current-session URI remains preferred over path-based recovery. Existing folder-backed and persisted URI recovery, write-permission checks, and SAF fallback behavior are retained.
- Existing playback, playlist, folder-management, metadata editing, and locale behavior is otherwise unchanged.
