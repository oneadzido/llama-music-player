# Llama Music Player v2.1.3

**Release date:** December 19, 2026

## Overview

Version 2.1.3 refines Eʋegbe album terminology in playlist sorting, improves the handoff between startup messages, and ensures folder-scan progress feedback is dismissed when the app task is removed before the scan completes.

## Fixed

- **Folder-scan notification cleanup:** Dismisses the persistent folder-sync progress notification when the app task is removed before the scan completes, preventing stale progress feedback from remaining visible.
- **Eʋegbe album terminology:** Corrects the album name in playlist sorting labels and sort-confirmation toasts to `ALBƆMU`, matching the established `Albɔmu` term used elsewhere in the interface.
- **Initialization-toast handoff:** Extends the delay before playlist-restoration feedback can appear from 200 ms to 500 ms, preserving the existing 150 ms fade-out while providing a clearer visual separation between startup overlays.
