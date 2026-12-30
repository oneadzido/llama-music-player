# Llama Music Player v2.3.7

**Release date:** December 30, 2026

## Overview

Version 2.3.7 improves Metadata Editor permission reuse and corrects Folder Manager validation so folder scans require persisted read access rather than write access.

## Fixed

- **Metadata Editor permission reuse:** Checks for an existing persisted writable URI before repeating document resolution. Automatically resolved tree-backed document URIs are saved for subsequent editor opens. The existing automatic resolution path remains primary, with the SAF picker retained as its fallback.
- **Folder Manager access validation:** Validates selected folders against persisted read permission for scans. Folder discovery and playlist synchronization do not require write access; Metadata Editor write operations continue to require persisted read/write permission.

## Preserved

- Permission resolution and URI persistence for Metadata Editor MODIFY remain on the background metadata executor with the existing progress feedback and overlap protection.
- Existing playlist scan, folder selection, playback, metadata editing, and locale behavior is otherwise retained.
