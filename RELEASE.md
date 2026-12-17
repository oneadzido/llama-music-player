# Llama Music Player v2.1.0

**Release date:** December 17, 2026  

## Overview

Version 2.1.0 brings a broader, carefully balanced interface palette, more considered equalizer profiles, and smoother playlist updates.

## Fixed and improved

- Sixty named theme colours in a continuous transition order: Royal Llama `#B08F52` first, all fourteen neon shades immediately after it, then thirty-eight classic chromatic shades beginning with Crimson Red and flowing through warm reds, orange, amber, gold, yellow, lime, green, teal, cyan, blue, violet and pink, followed by Pale Brass, Champagne Glow, Porcelain White, Cloud Silver, Ash Grey, Charcoal Mist and Slate Grey, with Charcoal Mist lightened to `#737B82` for clearer separation from the dark interface background.
- Sixty level-centred equalizer presets, kept within ±3 dB, localized across sixteen languages and mapped by frequency to each device's supported bands.
- Ambient now has a distinct profile; Custom and Zero remain available.
- Playlist transitions update the current-row highlight without rebuilding the full list. Actual queue changes trigger the refresh, and folder synchronization publishes the completed list as one update.
- Metadata editor no-change messages use the normal two-second duration.

## Preserved

- Saved three-tier playlist restoration before background library reconciliation.
- MusicService ownership of playback and playlist state.
- Existing custom equalizer settings and preset index compatibility.
