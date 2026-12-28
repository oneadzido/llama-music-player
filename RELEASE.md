# Llama Music Player v2.3.4

**Release date:** December 28, 2026

## Overview

Version 2.3.4 corrects Eʋegbe metadata placeholder capitalization and unifies playlist synchronization messages across the app.

## Fixed

- **Eʋegbe metadata placeholders:** Capitalizes the artist, album, and genre unknown-value labels consistently with the title label.
- **Playlist synchronization messages:** Uses one shared progress string and one shared completion string across Folder Manager, library, and service synchronization flows, removing duplicate resources in all locales. The Eʋegbe completion wording is “Hagbalẽ la wɔ yeye”.

## Preserved

- Playlist synchronization behavior remains unchanged; only the shared resource names and locale definitions are consolidated.
- Existing playback, playlist, folder-management, metadata, and locale behavior is otherwise unchanged.
