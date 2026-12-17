# Llama Music Player v2.1.0

**Release date:** December 17, 2026  

## Overview

Version 2.1.0 brings a broader, carefully balanced interface palette, more considered equalizer profiles, and smoother playlist updates.

## Fixed and improved

- Sixty named theme colours arranged in ten groups, including 46 classic shades and 14 neon shades. The groups cover gold, yellow and lime, green, teal and cyan, blue, purple and violet, pink and red, orange and coral, white and neutrals, and neon. Royal Llama `#B08F52` is the default.
- Sixty level-centred equalizer presets, kept within ±3 dB, localized across sixteen languages and mapped by frequency to each device's supported bands.
- Ambient now has a distinct profile; Custom and Zero remain available.
- Playlist transitions update the current-row highlight without rebuilding the full list. Actual queue changes trigger the refresh, and folder synchronization publishes the completed list as one update.
- Metadata editor no-change messages use the normal two-second duration.

## Preserved

- Saved three-tier playlist restoration before background library reconciliation.
- MusicService ownership of playback and playlist state.
- Existing custom equalizer settings and preset index compatibility.
