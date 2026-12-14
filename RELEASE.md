# Llama Music Player v1.9.1

**Release date:** December 14, 2026

## Overview

Version 1.9.1 keeps the folder-sync progress toast visible for the full duration of an active folder scan, including when the user leaves Folder Manager and returns to Music Player.

## Fixed

- Keeps the persistent folder-sync toast alive between scan progress callbacks through the existing PlaylistManager heartbeat.
- Removes the blocking dim-and-spinner overlay from folder updates; NavigationController continues managing navigation controls while ToastManager presents scan progress.
- Publishes song-discovery progress through the existing BroadcastTranslator application event channel, allowing the visible Activity to keep updating the toast after the initiating Folder Manager Activity is destroyed.

## Preserved

- Existing folder scanning, progress throttling, completion handling, and playlist synchronization pathways.
- Existing callback behavior for Folder Manager while it remains alive; application-level progress events supplement it for Activity transitions and recreation.
- Existing persistent progress toast presentation and Folder Manager update controls; folder updates do not block the screen with OverlayManager.
- MusicService playback authority and existing playlist, scope, and queue behavior.
