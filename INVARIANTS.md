# Engineering Invariants

These rules define state ownership and observable behavior across the Llama Music Player source tree.

## 1. State ownership

| State or responsibility | Owner | Consumer contract |
|---|---|---|
| Current song, playback state, position, duration, queue, scope, repeat, shuffle, transitions | `MusicService` | Read published state and send commands to the service |
| MediaPlayer lifecycle and audio-session lifecycle | `MusicService` | Do not call the player directly from UI components |
| Imported and loose local-song snapshots | `MusicLibrary` | Treat returned values as library data, not playback authority |
| Persisted song and metadata records | `SongDatabase` | Persist changes through the database-owning operation |
| Folder scans and genre enrichment | `PlaylistManager` | Observe operation callbacks and lifecycle-safe completion |
| External audio-library change detection | `StorageObserver` | React only to relevant library changes |
| Playback presentation | `PlaybackSnapshot` and `PlaybackWindow` | Render immutable publications without deriving queue order |
| Shared decoded artwork | `AlbumArtCache` | Reuse cache entries across presentation lifecycles |
| Theme and locale | `ThemeManager` and `LanguageManager` | Apply selected values to the current surface |
| Audio-effect configuration | `EqualizerManager` | Coordinate native effects through the service audio session |

## 2. Song identity

1. A song is identified by its normalized file path.
2. Cross-list reconciliation resolves current, target, pending, grace-period, and saved-song identities by path.
3. An index is valid only for the exact list snapshot from which it was obtained.
4. Title, artist, album, display text, and transient indices are not song identity.
5. A SAF URI and its resolved path must refer to the same file. An unresolved URI must not be paired with an unrelated path.
6. Metadata Editor path association requires a path resolved from the selected URI or an exact URI-to-path association already stored in the database; display-name and file-size similarity are not identity evidence.
7. Folder membership is determined by normalized path boundaries, not folder-name prefixes. An unresolved folder URI is not converted into a guessed filesystem path.

## 3. Playlist projections

`MusicService` owns three playlist projections:

- **Full Playlist:** the committed ordered library view.
- **Scoped Playlist:** Full Playlist filtered by the active playback scope.
- **Current Playlist:** the active playback queue, including current or pending Grace Period Songs when needed to complete a transition.

Rules:

1. The service derives Scoped Playlist and Current Playlist from Full Playlist.
2. Scope and sort changes are applied through the service's playlist rebuild path.
3. Current and pending songs are retained by path while the grace-period contract applies.
4. A Grace Period Song remains eligible to finish its existing playback transition; it does not become a new manual Next or Previous destination solely because it is present in Current Playlist.
5. A normalized file path appears at most once in a playlist projection.
6. Imported-folder ownership takes precedence over Loose Tracks for the same file.
7. Missing or unreadable files are removed from the visible and service-owned queue projections when detected.
8. Selecting a playlist row sends its exact path to `MusicService`; the service owns preparation and playback.
9. An incoming song is an optional playback request. Library loading and normal playlist publication proceed independently.
10. `PlaylistActivity` commits staged favorite changes through `MusicService` before requesting a sort, so sorting cannot restore stale favorite flags. Presence in the Current Playlist as a Grace Period Song does not imply active-scope membership or determine the song's favorite status.
11. When a scope change excludes a loaded current song, `MusicService` retains that song as a Grace Period entry while its player is `PLAYING`, `PAUSED`, or `READY`. This also applies when the new scope is empty. Retention does not add the song to Full Playlist or the new Scoped Playlist, and does not make it a manual Next or Previous destination.
12. Scope reconciliation must not replace an excluded loaded current player solely because its song is outside the new scope. The existing player generation and current-song identity remain authoritative until normal completion or a user-requested transition resolves against the new scope. A paused or ready current song that remains in scope keeps the existing finished-song completion behavior; a mid-song pause must not auto-advance because of a scope change.
13. Playback snapshot revision and playlist revision are separate. A playback transition that preserves Current Playlist membership and order updates the selected row without rebuilding the list; a membership or order change advances the playlist revision.
14. During library synchronization, `PlaylistActivity` defers queue-revision refreshes until the completed service playlist is published. Discovery progress is never rendered as incremental playlist membership.
15. Playlist refresh producers and consumers use `BroadcastTranslator.ACTION_REFRESH_PLAYLIST` as the sole action constant.

## 4. Playback state

Volume-boundary input is handled by `MusicPlayer` and sends commands through `MusicService`. At zero music-stream volume, a further volume-down key action or downward volume gesture pauses active playback. At maximum music-stream volume, a volume-up key action or upward volume gesture resumes paused playback when the normal focus and readiness checks permit it.

1. `MusicService` is the only playback authority. UI, notification, Bluetooth, headset, and media-session actions send commands to it.
2. MediaPlayer operations are serialized on the service's player execution context.
3. Preparation and playback start are separate milestones. A prepared song that has not started is `READY`, not `PLAYING`; a previously started song that is paused remains `PAUSED`, including when playback reaches the end of the queue.
4. A failed incoming candidate does not create a new Loose Tracks record or remain as a temporary queue entry.
5. A failed incoming candidate does not remove an existing library record for the same path.
6. If an incoming candidate cannot play, the service resolves a playable target from its normal playback queue and active scope.
7. Completion from the active player generation is handled without estimating whether the media reached its end. It selects its successor according to scope, repeat mode, shuffle history, and queue rules; a pause committed before completion handling is preserved. If completion reaches the end of the active scope, the service retains the completed state and prior playback intent even though the player is rewound for replay, so a later scope change can hand off to a newly eligible successor. Explicit resume or seek cancels that deferred handoff. A scope change also defers queue reconciliation when the active generation's completion callback is already queued, allowing that callback to remain authoritative.
8. A scope change must not increment the generation of a retained `PAUSED` or `READY` MediaPlayer. Its completion listener is bound to the generation installed with that player, and pausing does not release or replace it. If reconciliation replaces the player or tears playback down, the normal transition path advances generation.
9. User pause, audio-focus interruption, Bluetooth pause, and service lifecycle state remain distinct inputs to playback intent.
10. A valid prepared or paused song is not an empty-player state.
11. Play and Pause control availability follows whether the service has a valid prepared playback target; it is not inferred from `isPlaying()` alone.
12. The service's accepted `PAUSED` snapshot is the sole UI source for the frozen seek position. The periodic player UI writer updates position only while the service is `PLAYING`, and pause invalidates any in-flight MediaPlayer position read.
13. During a seek-bar drag, intermediate progress is presentation-only; release submits one seek command to `MusicService`. The service remains the sole owner of the committed position and preserves pending seeks received during `PREPARING`.
14. The startup “Just a moment” message begins only after permissions and the battery-optimization request are resolved. It ends only after the service publishes `READY`, `PAUSED`, or `PLAYING`, or explicitly completes initial restoration in the no-song `IDLE` state. An unresolved initial `IDLE` snapshot is not sufficient.
15. An explicit `ACTION_INITIALIZE` client start and a null-intent sticky restart must restore the last committed full-playlist snapshot before background library reconciliation. The snapshot is a startup checkpoint; `MusicService` remains the sole authority for live playlist state.
16. Every committed full-playlist change, including sorting, incoming admission, and removal of unavailable files, must update the persisted playlist snapshot. A deliberate library reset must clear it.
17. Background library reconciliation must not clear or withhold the restored playlist. It publishes the reconciled service-owned result only after the background database/filesystem work completes.

## 5. Library and storage

1. Folder selection records the selected document tree and its permissions.
2. The explicit Folder Manager **UPDATE** action runs the folder scan.
3. `StorageObserver` detects relevant audio-library changes during normal use and requests the synchronization flow; folder selection alone does not start a scan.
4. Library reads, database work, and filesystem traversal do not block the main thread.
5. A newer library snapshot supersedes an older asynchronous result.
6. Service playlist publication preserves the current or preparing song by path when that path remains valid.
7. Loose Tracks contain readable local files not owned by an imported folder.
8. Folder Manager and Playback Scope dialog counts use library data; playback queue order and state remain service-owned.
9. Folder updates do not acquire a blocking `OverlayManager` dim layer. `NavigationController` manages navigation-button state, while `ToastManager` owns persistent scan progress and `BroadcastTranslator` delivers updates to the visible Activity even if Folder Manager is destroyed. Scan completion or failure ends the progress operation.
10. Folder-scan reconciliation compares normalized file-path identities across the imported and loose tables. Imported-folder ownership takes precedence, and a normalized path is persisted and exposed at most once across those sources.
11. Rebuilding the in-memory library uses the same normalized path identity, so equivalent path spellings cannot create duplicate imported or loose entries in the full-library projection.
12. `StorageBrowser` separates folder selection from audio-document selection; audio-only type sort modes must never be available in folder mode.
13. A Storage Browser starting URI is only a navigation hint. Android-returned SAF grants and provider-issued document IDs are authoritative; a provisional audio selection is returned only after the exact target is resolved under the returned or previously persisted grant.
14. Reusing a persisted tree grant must resolve the selected provider document, not substitute a same-named file. An unresolved or mismatched target must fail rather than silently select another document.
15. Playback Scope folder filter labels use start ellipses, matching Folder Manager, so the end of a long folder name remains visible.
16. Storage Browser type sorting groups audio documents by case-insensitive filename extension, keeps names A-Z within a type, and places entries without an identifiable extension after identified types. Directories remain before documents.
17. Storage Browser sort changes use the established `ToastManager` sort toast and retain the overlay for at least 500 ms and until the rendered list settles.
18. In Storage Browser audio mode, sorting preserves the provisional audio selection by provider document identity and restores its highlight and scroll position when that document remains in the filtered results. A filtered-out or missing selection is never replaced with another entry.
19. Folder mode returns the tree URI and permission flags actually issued by Android; a browser starting-location hint is never treated as a grant. Newly granted folders are registered only after the caller receives the successful result.
20. Audio-mode row selection is provisional until the exact provider document is resolved under a persisted tree grant or a newly returned containing-folder grant. The returned tree must cover the selected file, and the resolved provider document must match that selection; a failed or mismatched resolution is rejected, never replaced by a same-named file.
21. `MetadataEditor` uses Storage Browser only for SELECT. MODIFY retains its direct native SAF permission workflow and its write-permission requirements. A verified folder grant obtained for SELECT registers the folder and promotes only the known selected song; it does not trigger a full folder scan.

## 6. Metadata

1. Metadata is loaded from the file target supplied to the editor when that editor session opens.
2. The Music Player entry point supplies the service's current display-song path and matching URI.
3. A SAF-selected alternate file belongs only to the active editing transaction.
4. The editor's read target, granted URI, and write path identify the same file.
5. Asynchronous metadata results are associated with their editor session and target path.
6. Metadata writes update the matching imported or Loose Tracks record without creating duplicate ownership.
7. Metadata and artwork file operations do not synchronously block the main thread.
8. The empty-state SELECT workflow uses Storage Browser to choose an exact provisional audio document; the editor may commit that target only after the required access is resolved and the returned URI and path identify the same file.
9. MODIFY for the currently loaded song remains a separate native SAF permission workflow and must obtain the write access required by metadata editing. It does not route through Storage Browser.

## 7. UI and artwork

1. Activities and dialogs render state owned by their respective service or manager.
2. A temporary service-binding gap is not evidence that the library or playback queue is empty.
3. A confirmed empty playback snapshot renders the no-song state.
4. A `PlaybackSnapshot` and `PlaybackWindow` used together describe the same service publication.
5. Artwork callbacks are accepted only for the request and playback-window identity that initiated them.
6. Theme and language changes do not alter playback identity, queue, or play state.
7. Routine Activity recreation reuses valid cached artwork for the same song.
8. The carousel renders the service's window and does not maintain its own playlist or authoritative index.
9. When the current song path changes, the carousel retains the outgoing artwork until the incoming path reaches a final decode result. A decoded bitmap permits the artwork transition; a completed decode with no usable bitmap permits the final placeholder. A timeout must never substitute for artwork completion.
10. A user-initiated swipe commit waits for unresolved destination artwork before beginning the commit animation or dispatching its playback request. The intended direction and request are retained while waiting.
11. For a song change while the artwork viewport is visible, `MusicPlayer` commits title and artist on the settle frame for the matching carousel window. When adaptive layout hides the artwork viewport, title and artist follow the latest accepted service snapshot immediately; the carousel retains the pending artwork transition and resumes it when a measured viewport returns. Transport and seek state may update immediately from the latest accepted service snapshot. Same-song metadata-only updates may commit text immediately.
12. An artwork read or decode failure is not evidence that a song has no embedded artwork. Only a completed lookup that finds no embedded picture permits the themed placeholder as the final artwork result. A cache miss after bitmap eviction requires another lookup; it is not a no-art result.
13. For a changed song path, `NotificationController` retains the previous complete notification and media-session state until the new artwork lookup reaches a final result. New metadata and artwork are published together; an authoritative no-song state may clear the notification.
14. Library discovery progress is not an authoritative playlist snapshot. `PlaylistActivity` does not add discovered songs individually and changes its queue from the completed service playlist publication.
15. Whenever Playlist search is active, the normal toolbar is hidden and the themed search bar occupies its position in every window size, orientation, and multi-window configuration.
16. Closing search restores the normal toolbar and hides the search bar. The toolbar must not remain hidden after search ends.
17. The themed search bar must retain a toolbar-equivalent vertical footprint in both ordinary and constrained layouts; its presentation must not depend on measured window-mode detection or change in response to keyboard-driven resizing.
18. Search uses the themed in-app input field and Android soft keyboard. Filtering is performed against the service-owned current playlist; `SearchHelper` does not become an owner of playlist data or sorting.
19. Search activation continues to use the existing single-instance guard so repeated taps cannot create overlapping search sessions.
20. The themed in-app search field is the only search interface. The Android IME may provide the keyboard, but fullscreen extract UI must be disabled so it never replaces the themed field.
21. Playlist search uses its approved localized SEARCH terminology; Storage Browser may use a distinct localized search action where its terminology differs. Search-results headings remain distinct from no-match messages.
22. The clear control clears a non-empty query without closing search; when the query is already empty, activating the same control closes search and restores the normal toolbar.
23. When the displayed song is retained for the Grace Period but is outside the active scope, its `PlaybackWindow` contains no previous or next paths. The carousel may retain already-rendered outgoing neighbour images locally, but those images are presentation-only and must never become swipe or transport destinations. When the committed replacement is not a neighbour in the outgoing window, the carousel reveals the actual replacement directly; it must not transition through a provisional first or last scoped song.
24. `PlaylistActivity` focuses the current row by its song path, including when that path is present only as a Grace Period entry. A transient null display-song update must not clear its highlight or remove its row while the path remains in the service-owned Current Playlist; membership changes only when the service publishes the queue revision that removes it. Opening or resuming Playlist focuses the retained current path when normal focus conditions permit. System Back closes active search first; otherwise it returns to Music Player.

## 8. Async work and lifecycle

1. Every asynchronous state mutation validates its request, session, generation, path, or lifecycle identity before commit.
2. Operations that publish a start state also publish a terminal state for success, no-work, cancellation, and failure.
3. Terminal completion releases loading gates on every outcome.
4. Progress reflects actual work; a zero-work operation does not display a moving progress state.
5. Destroyed Activities do not receive view mutations from late callbacks.
6. Activity lifecycle events do not own service playback lifetime.
7. Executors, handlers, receivers, observers, bindings, and listeners have explicit cleanup.
8. Use existing callback and event paths instead of main-thread waits or polling.

## 9. Resources and compatibility

1. Keep the Java and Android Views architecture and the existing playback engine.
2. Retain API-level guards for supported Android versions.
3. User-visible text comes from localized resources.
4. Localized message strings follow the project punctuation convention and do not add a terminal full stop.
5. Locale resources use consistent string identifiers and matching placeholders.
6. Modified source and resource files follow the project's file-header and version conventions.
7. Permission, access, and selection wording retain their distinct meanings: permission describes authorization, access describes the ability to use a resource, grant access describes the authorization action, and select/reselect describes choosing an item. Preserve these semantic distinctions in every locale, but do not require a one-to-one vocabulary mapping where a locale naturally uses the same term for permission and access. A request to restore permission must not be translated as selecting the same file again unless the user genuinely must choose it again.
8. Write permission remains distinct from general file access because metadata editing requires write capability. User-facing messages must identify that requirement when it is the reason for the prompt.
9. Resource identifiers retain their established semantic role. Do not rename identifiers merely to make them match a revised message phrase; change an identifier only when its own meaning or ownership is genuinely inaccurate. Locale translations must follow the actual UI/code context rather than mechanically mirror English wording.

## 10. Internal communication

1. Internal broadcast events are package-scoped and protected by the app's signature-level `com.ark.llama.permission.INTERNAL_BROADCAST` permission. Receivers enforce that permission; Android 13 and later registrations are additionally `RECEIVER_NOT_EXPORTED`.
2. Internal broadcasts deliver events and requests, not authoritative playback state. Playback clients reconcile from `MusicService` and its published snapshots; broadcast extras do not supersede service-owned state.
3. Components use `BroadcastTranslator.sendInternalBroadcast()` for this channel rather than emitting unprotected implicit broadcasts directly.
4. Typed in-process events are registered and posted through `BroadcastTranslator` and greenrobot EventBus; they do not replace service-owned playback state.
