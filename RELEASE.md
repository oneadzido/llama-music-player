# Llama Music Player v2.1.5

**Release date:** December 19, 2026

## Overview

Version 2.1.5 ensures Folder Manager refreshes its folder list after the initial library and Loose Tracks snapshots have finished loading.

## Fixed

- **Loose Tracks visibility:** Rebuilds the Folder Manager list when the initial asynchronous library load completes, so existing loose-track records are reflected even when the first display pass occurs before the in-memory loose-track cache is ready. This uses the already-loaded database snapshot and does not start a full media scan or modify saved loose-track records.
