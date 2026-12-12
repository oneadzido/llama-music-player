# Llama Music Player — Engineering Invariants

**Applies to:** the complete Android application source tree  
**Purpose:** preserve established behavior and ownership boundaries during every change

This document is a behavioral contract, not a proposed redesign. The implementation remains Java, Android Views, the existing `MusicService`, the existing playback engine, and the existing library/database architecture.

## 1. Authority and ownership

| State or responsibility | Authoritative owner | Consumers must not do |
|---|---|---|
| Current song, playback state, position, duration, queue, scope, repeat, shuffle, transition | `MusicService` | Maintain a competing playback timeline or queue |
| Audio execution and player lifecycle | `MusicService` on its player execution thread | Call the player directly from an Activity, adapter, receiver, or dialog |
| Imported and loose local-song snapshots | `MusicLibrary` | Treat a screen's cached list as the library authority |
| Persisted song and metadata records | `SongDatabase` | Assume an in-memory `Song` mutation is persisted |
| Genre extraction and progress | `PlaylistManager` | Hold playlist refresh hostage after terminal completion |
| External storage-change detection | `StorageObserver` | Start an unsolicited folder import/scan |
| Published playback view | immutable `PlaybackSnapshot` / `PlaybackWindow` | Mutate a published snapshot or infer queue order in the UI |
| Artwork bitmap reuse | `AlbumArtCache` | Evict the shared cache for routine theme/language recreation |
| Current edit target and SAF-selected transaction target | `MetadataEditor` | Reuse a prior transaction's selected file on a later editor opening |
| Screen-only row state | Activity/adapter-owned values | Mutate service/library-owned `Song` instances optimistically |

## 2. Identity invariants

1. A song is identified by its file path, not by its title, artist, display label, or transient list index.
2. Every cross-list reconciliation resolves current, target, pending, grace-period, and saved-song identities by path.
3. A list index is valid only for the exact list snapshot from which it was obtained.
4. Comparisons and duplicate prevention must use one consistent path identity policy. Do not introduce title-based fallback identity.
5. A URI selected through SAF is bound to the path it independently resolves to or to a database record that confirms that exact URI/path association.

## 3. Three-playlist invariants

`MusicService` owns three distinct projections:

- **Full Playlist (`mFullPlaylist`):** committed library songs in the active sort order.
- **Scoped Playlist (`mScopedPlaylist`):** songs eligible under the active playback scope.
- **Current Playlist (`mCurrentPlaylist`):** the active queue, including only the current/target/pending grace-period exceptions required to complete a transition.

Rules:

1. The Full Playlist is the source for deriving the other two lists.
2. Scope and sort changes rebuild the projections through the service's established rebuild path.
3. Current, target, and pending songs are preserved by path where the grace-period contract permits.
4. A grace-period song preserves an already-started transition; it does not silently become a new manual Next destination.
5. One normalized file identity appears at most once in a projection.
6. Imported-folder ownership takes precedence over Loose Tracks. A file inside an imported folder is not also a Loose Track.
7. Missing/unreadable files are removed from the appropriate persisted and in-memory source and cannot remain playable or visible after refresh commits.
8. A user tapping a visible song must cause the service to prepare and play that exact path. The UI must not infer success from the tap itself.
9. A manually requested song outside the active scope is admitted to the Current Playlist through the service's pending/target grace-period rebuild path; callers must not append directly to the derived queue.

## 4. Playback invariants

1. `MusicService` is the only playback authority. UI, notification, Bluetooth, headset, and media-session actions send commands to it.
2. Player calls are serialized on the service's player execution context; service state transitions are serialized on the service's state-owning context.
3. Preparation success and playback start are separate milestones. A prepared-but-not-started song is `READY`, not `PLAYING`.
4. A failed prepare/start does not commit a new incoming file to the library or queue.
5. A failed incoming candidate is discarded; fallback is resolved by path and prepared as `READY`, awaiting explicit Play.
6. A failed incoming candidate must not delete an already-existing library record for that path.
7. Completion is processed once and resolves its successor using the current scope, repeat mode, shuffle history, and queue rules.
8. User pause, audio-focus interruption, Bluetooth pause, and cold-start restoration are distinct causes and must not overwrite one another's intent.
9. Restoring the last song must not wait for a full library scan when a valid saved path can be resolved independently.
10. A paused valid song is not an empty-player state.

## 5. Library and storage invariants

1. Folder selection is persisted; each `MusicLibrary` instance must refresh its local selected-folder set before rebuilding a snapshot after another component changes it.
2. Importing a folder does not itself trigger the explicit scan/update operation.
3. `StorageObserver` detects library changes during ordinary use and requests the established synchronization flow; it is not a substitute for the Folder Manager Update action. Debounced notifications are coalesced, automatic scans are separated by at least two minutes, and changes observed during an active scan are covered by that scan rather than queued as another scan.
4. A completed library refresh is applied to the service before the UI is told that the playlist is current.
5. Folder Manager counts, Playlist counts, scope-dialog Loose Tracks counts, and service projections must derive from consistent refreshed data.
6. Database reads/writes and filesystem traversal must not hold UI-thread locks or block the main thread.
7. Concurrent loads/refreshes must not allow an older snapshot to overwrite a newer committed snapshot.
8. Database promotion between Loose Tracks and imported-folder ownership must be transactional or otherwise prevent duplicate ownership during intermediate states.
9. A successfully committed folder scan queues genre enrichment from `PlaylistManager`; the continuation must not depend on a Folder Manager or Music Player Activity callback, or on `MusicService` completing a separate refresh first.

## 6. Metadata invariants

1. Each new Metadata Editor opening resolves fresh metadata for the song playing at that time.
2. A SAF-selected alternate file belongs only to that editing transaction.
3. The editor's read target, granted URI, and write path must all refer to the same file.
4. An unresolved URI must never retain an unrelated previous path.
5. Async metadata results carry a generation/session identity; stale callbacks cannot overwrite a newer selection or editor session.
6. Metadata writes update the correct existing database source (imported or loose) and must not create duplicate records in the other source.
7. Metadata editing must not synchronously wait on the main thread for service state or playback callbacks.

## 7. Snapshot, UI, and artwork invariants

1. Activities and dialogs render service-published state; they do not invent playback state from stale local indices.
2. A transient service-binding gap is not proof of an empty library or empty player.
3. A confirmed empty service snapshot eventually renders the true empty state; a stale song must not remain indefinitely.
4. A `PlaybackWindow` and its `PlaybackSnapshot` must represent the same publication/transition identity when used together.
5. Asynchronous artwork loads are accepted only for the song/window generation they were requested for.
6. Theme and language changes do not change playback identity, pause state, queue, or current artwork.
7. Activity recreation must reattach to the service and synchronize before showing a false empty placeholder.
8. Shared artwork cache eviction is reserved for memory pressure or explicit cache invalidation, not ordinary theme/language changes.
9. Transport icon enablement/theming preserves the established `canEnable, canEnable` arguments for Play and Pause; do not substitute `isPlaying` or `canPlay`.

## 8. Async, threading, and lifecycle invariants

1. Every async result that can mutate state must prove it still belongs to the current request/session/generation before committing.
2. Every operation that announces START must eventually publish a terminal completion on success, no-work, cancellation, and failure paths.
3. Terminal completion releases UI loading gates even if the worker failed.
4. Progress represents actual work; zero-work operations do not display misleading progress.
5. Destroyed Activities do not receive UI mutations from late callbacks.
6. Activity destruction/recreation does not destroy service-owned playback state.
7. Executors, handlers, receivers, observers, service bindings, and listeners have explicit lifecycle cleanup.
8. Avoid synchronous waits on the main thread and avoid polling when an existing callback/event path provides completion.

## 9. Compatibility, resources, and release invariants

1. Preserve the existing Java/Android Views architecture; do not add Kotlin, Compose, a second playback engine, or an unnecessary event bus.
2. Preserve API-level guards and supported minimum Android behavior.
3. User-visible text comes from localized resources; localized toast/message strings follow the project's punctuation convention (no added terminal full stop).
4. Resource identifiers and string keys remain consistent across locale files; translations still require semantic review.
5. No unrelated formatting, import reordering, layout redesign, or broad refactoring is bundled into a behavioral fix.
6. Every modified Java/XML file receives the project's required version header update when the release brief requires it.
7. Documentation describes current behavior, not historical fix narratives, unless the document is explicitly a changelog/release note.

## 10. Change review gates

Before editing, record the root cause, authoritative owner, affected invariants, failure paths, preserved behavior, and expected verification. After editing:

- inspect the complete changed methods and their callers;
- search for duplicate writers and stale index/path assumptions;
- inspect every success, failure, cancellation, no-work, and lifecycle path;
- run resource/XML validation and string-key consistency checks;
- run available Java/Gradle compilation and static checks;
- verify ZIP integrity and exact extracted contents for release archives;
- report device-only scenarios as unverified unless actually exercised.

A change is not complete merely because its immediate screen or method appears correct. It must preserve all related invariants.
