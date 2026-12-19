# Llama Music Player v2.1.3

**Release date:** December 19, 2026

## Overview

Version 2.1.3 ensures folder-scan progress feedback is dismissed when the app task is removed before the scan completes.

## Fixed

- **Folder-scan notification cleanup:** Removes the persistent folder-sync progress notification when the app task is dismissed, preventing an abandoned progress notification from remaining in the notification shade. The underlying scan lifecycle and playback service behavior remain unchanged.
