# Llama Music Player v2.3.8

**Release date:** December 30, 2026

## Overview

Version 2.3.8 keeps the Metadata Editor MODIFY permission-resolution overlay visible for a minimum of 250 ms, matching the playlist sorting overlay.

## Changed

- **Metadata Editor overlay duration:** Holds the permission-resolution overlay for at least 250 ms from the start of the MODIFY permission check, preventing a brief flash when resolution completes quickly. The delay is scheduled on the main thread and does not block permission resolution.

## Preserved

- The permission-resolution toast remains temporary and is displayed above the overlay.
- Existing background permission resolution, URI reuse, SAF fallback, folder scanning, playlist synchronization, and localization behavior are retained.
