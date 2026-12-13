# Llama Music Player v1.9.0

**Release date:** December 13, 2026

## Overview

Version 1.9.0 strengthens service-owned playback and library coordination, supports optional incoming-song playback alongside normal library loading, and synchronizes metadata changes across the player and playlist while preserving the active song's playback state.

## Fixed

- Validates incoming songs through the normal MediaPlayer prepare-and-start path before creating new Loose Tracks records. A failed incoming attempt leaves no new library record or temporary queue entry.
- Resolves the saved playback song or the first readable song in the active playback scope when an incoming request cannot play.
- Resolves in-flight playback preparation and start callbacks against stable song paths in the current playlist.
- Observes committed SAF document trees and MediaStore audio changes, with storage notifications coalesced during normal use.
- Keeps folder scanning, storage-observer registration, and genre enrichment independent of the Folder Manager Activity lifecycle.
- Loads Metadata Editor from the current service song for each editing session and confines an alternate SAF-selected file to its active edit transaction.
- Propagates successful metadata edits through MusicService to the player display, service-owned playlist, visible playlist row, and artwork presentation.
- Refreshes the visible playlist from the service-owned playlist after metadata changes, preserving its active sort order, search results, and current-playing marker.
- Preserves the active song's playback position and prior playing or paused state across a metadata write.
- Adopts the initial service song directly in the album-art carousel without presenting it as a track transition during initial presentation or Activity recreation.
