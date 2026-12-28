# Llama Music Player v2.3.4

**Release date:** December 28, 2026

## Overview

Version 2.3.4 corrects Ewe metadata placeholder capitalization, unifies playlist synchronization messages, and aligns Metadata Editor artwork loading with the player carousel.

## Fixed

- **Eʋegbe metadata placeholders:** Capitalizes the artist, album, and genre unknown-value labels consistently with the title label.
- **Playlist synchronization messages:** Uses one shared progress string and one shared completion string across Folder Manager, library, and service synchronization flows, removing duplicate resources in all locales. The Eʋegbe completion wording is “Hagbalẽ la wɔ yeye”.
- **Metadata Editor artwork loading:** Keeps the artwork preview hidden while metadata is loading and displays the themed placeholder only after the loaded file is confirmed to have no embedded artwork, matching the player carousel.

## Preserved

- Playlist synchronization behavior remains unchanged; only the shared resource names and locale definitions are consolidated.
- Existing playback, playlist, folder-management, metadata, and locale behavior is otherwise unchanged.
