# Llama Music Player v2.4.0

**Release date:** January 1, 2027

## Overview

Version 2.4.0 introduces an app-owned Storage Browser for locating music-containing directories, navigating accessible storage, and selecting folders or audio documents. The browser provides navigation and selection; Android's Storage Access Framework remains the authority for issuing new document and folder permissions. Existing persisted grants are reused where they already provide access.

## Improved

- **Storage Browser:** Adds `StorageBrowser` and `BrowserAdapter` as the app-owned navigation and selection interface used by Folder Manager and Metadata Editor's SELECT workflow. The browser supports folder and audio-document modes, search, path navigation, saved SAF tree access, and the existing themed controls and overlays.
- **Selection presentation:** Audio-document rows use the preset and theme selection scale animation; Playback Scope folder names use start ellipses like Folder Manager.
- **Storage discovery:** Uses MediaStore to discover directories containing indexed audio across attached external storage volumes. The primary shared-storage root remains available when the media index is empty or unavailable. This index assists navigation; it does not grant access or claim that unindexed directories do not exist.
- **Folder authorization:** Folder selection opens Android's `ACTION_OPEN_DOCUMENT_TREE` picker with the selected location supplied as an initial-location hint when it can be mapped safely. Android and the document provider decide the actual starting location and issue the returned tree grant. The grant and the permission flags actually returned by Android are persisted; Folder Manager stages the registered folder until the user activates **UPDATE**.
- **Audio selection:** Audio mode allows a provisional file selection. If an existing persisted tree grant covers the file, the browser resolves and returns that exact document directly. Otherwise it requests access to the containing folder through Android's tree picker, validates the returned grant against the provisional target, and resolves the exact provider document before returning it. A failed or mismatched resolution does not silently substitute another file.
- **Metadata workflows:** Metadata Editor's SELECT trigger opens Storage Browser in audio mode. MODIFY retains its direct native SAF permission workflow and does not open the custom browser. A verified containing-folder grant registers the folder and promotes only the known target song; it does not scan other staged folders.
- **Sorting:** Storage Browser supports NAME A-Z, NAME Z-A, OLDEST, and NEWEST in both modes. Audio mode additionally supports TYPE A-Z and TYPE Z-A, grouping audio documents by their case-insensitive filename extensions and sorting names A-Z within each type. Entries without an identifiable extension follow entries with known extensions. Type sorting is not available in folder mode. Sort-mode changes use the existing `ToastManager` sort toasts and retain the 500 ms minimum overlay duration until the visible list settles. In audio mode, sorting restores the provisional selection by provider document identity and scrolls to its new position when it remains visible in the filtered results.
- **Search and navigation:** Adds in-browser filtering, parent navigation, horizontally scrollable path presentation, and session navigation state that survives Activity recreation. The path viewport follows the active directory when the path changes without resetting unrelated manual scrolling.
- **Activity transitions:** Coordinates the native SAF launch with the caller Activity transition for Folder Manager and Metadata Editor SELECT and MODIFY. Android controls the native picker dismissal transition; the app does not claim to override it. Storage Browser retains its own slide-up entry and slide-down exit.
- **Playlist sorting:** Captures sort metadata once per operation and performs sorting on the existing background executor. The overlay remains visible through the authoritative `MusicService` sort commit, Activity list update, and rendered-row settling. Row animations are suspended while sorting, and generation checks discard stale results.
- **Localization:** Adds Storage Browser strings and sort labels/toasts across all supported locales, along with dedicated location-count plurals and the generic Playlist search empty state. Playlist and Storage Browser use their approved, context-specific Eʋegbe search terms; the search-results heading and teƒe location count retain their approved forms.
- **Resource organization:** Keeps only genuinely shared actions and text in shared groups. Class-owned resource identifiers use the exact owning Java class name in lowercase snake case (for example, `PlaylistActivity` becomes `playlist_activity`); strings, actions, and plurals are grouped under the matching class section across all 18 locales, without changing translated values.

## Preserved

- `MusicService` remains the playback authority; the Storage Browser does not own playback state or playlist membership.
- Absolute filesystem paths remain canonical song and folder-membership identities. SAF URIs remain provider access references, and a starting-location hint is never treated as proof of a grant.
- Folder Manager's explicit **UPDATE** action remains the authoritative full-folder scan. Registering a folder or promoting one verified Metadata Editor target does not scan other staged folders.
- Existing metadata validation, folder reconciliation, and playback ownership remain in place. Resource reorganization changes identifiers and placement only; translated values and displayed UI text remain unchanged.
