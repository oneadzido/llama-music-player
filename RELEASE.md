# Llama Music Player v1.8.8

**Release date:** December 11, 2026

## Overview

Version 1.8.8 orders player updates within each playback generation, prevents delayed player and artwork work from replacing newer state, and protects the active display from stale cold-start metadata.

## Fixed

- **Player state synchronization:** Publishes each player update with a monotonically increasing snapshot revision. MusicPlayer and AlbumArtCarousel reject older publications, including updates from the same playback generation.
- **Player display commits:** Checks the adopted playback window before committing title, artist, and timing, preventing a delayed UI update from replacing a newer song display.
- **Cold-start display:** Prevents the delayed previous-song preload from applying metadata or artwork after MusicService has an active playback display.
- **Artwork cache invalidation:** Invalidates in-flight artwork decodes by path token so a decode started before invalidation cannot repopulate the shared cache with stale artwork.

## Preserved

- MusicService as the playback authority and the existing playback generation, service publication, and UI event pathways.
- Existing carousel slots, transition timing, deferred commits, shared artwork cache, and placeholder behavior.
- Existing playback, queue, scope, and transport behavior outside stale-publication and artwork-invalidation handling.
