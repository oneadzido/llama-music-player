# Llama Music Player v1.9.7

**Release date:** December 15, 2026

## Overview

Version 1.9.7 prevents the notification from presenting temporary placeholders while the service is still restoring playback state and strengthens notification reconciliation against stale updates.

## Fixed

- Retains the last committed notification content while initial playback restoration remains unresolved, rather than treating an intermediate idle snapshot as an authoritative empty-player state.
- Rejects stale notification updates and obtains the rendered snapshot from the service's current playback state.

## Preserved

- MusicService remains the sole authority for playback state.
- Existing transition-pending handling and notification playback controls.
