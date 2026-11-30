# Llama Music Player v1.8.0

**Release date:** November 30, 2026

## Overview

Version 1.8.0 updates the Android toolchain and API target to 37 and includes reliability corrections for service binding, library concurrency, folder permissions, and database migrations.

## Fixed

- Android Gradle Plugin 9.5.0 and Gradle 9.6.0 are configured for API 37.
- Service binding registration is tracked independently from connection state in Music Player, Playlist, and Equalizer Activities. The app no longer registers a duplicate binding merely because the service process disconnects temporarily.
- Folder Manager SAF folder selection requests read/write/persistable access, passes the picker result flags through, and checks folder capacity before taking a persistent OS grant.
- Metadata Editor SAF file selection persists only the read/write flags actually returned by the picker; its Activity receiver, executor, album-art task, and handler cleanup paths were reviewed and retained.
- Library lock ordering and selected-folder snapshots are consistent during concurrent refresh and folder changes.
- SAF permission persistence uses only the access flags granted by the document provider.
- Failed database upgrades propagate and can roll back transactionally.

## Preserved

- All five declared Activities were reviewed: Music Player, Playlist, Equalizer, Folder Manager, and Metadata Editor. The three service-bound Activities received binding-accounting changes; Folder Manager and Metadata Editor received independent SAF/lifecycle review and targeted permission handling.
- Existing playback and transition architecture, playlist and sorting behavior, equalizer processing, metadata editing and its recovery path, folder-based library behavior, album art, and localization.
- Minimum supported Android version remains API 23.