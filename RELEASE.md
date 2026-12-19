# Llama Music Player v2.1.4

**Release date:** December 19, 2026

## Overview

Version 2.1.4 completes the Eʋegbe loose-track count wording and ensures an interrupted folder scan cannot leave stale progress feedback after the app task is removed.

## Fixed

- **Folder-scan lifecycle:** Cancels the in-flight scan and stops its progress heartbeat when the app task is removed, then dismisses the persistent overlay and library progress notification. This prevents later scan callbacks from keeping stale progress visible.
- **Eʋegbe loose-track count:** Uses `Adzɔge Hawo [ha %1$d]` for both singular and plural quantities.
