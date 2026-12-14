# Llama Music Player v1.9.4

**Release date:** December 14, 2026

## Overview

Version 1.9.4 makes track completion handling reliable across playback-state updates and keeps the end-of-queue state consistent with a previously played, paused session.

## Fixed

- Processes the active MediaPlayer generation's completion callback without rejecting it based on an estimated position that may lag the actual end of the track.
- Automatically starts the successor after normal playback completion while preserving a pause committed before the completion handler runs.
- Keeps the completed player in `PAUSED` at position zero at the end of the queue instead of reporting `READY`.

## Preserved

- Existing scope, repeat-one, repeat-all, shuffle, and successor-selection behavior.
- MusicService ownership of playback state and the existing MediaPlayer execution path.
