# Architecture

Llama Music Player is a local-first Android application built with Java, Android Views, a bound playback service, and an on-device music library.

Application source lives in `app/src/main/java/com/ark/llama`. Layouts, drawables, dimensions, strings, and locale resources live in `app/src/main/res`.

## System boundaries

### Playback service

`MusicService` owns playback and the queue used by playback. It coordinates the MediaPlayer lifecycle, playback state machine, current and target song identities, position and duration, repeat and shuffle modes, playback scope, audio focus, and audio-session lifecycle.

The service treats MediaPlayer's completion callback for the active generation as the authoritative end-of-track signal; it does not infer normal completion from an estimated playback position. A completion advances automatically unless a pause has been committed before the service handles the callback. At the end of the queue, the completed player remains `PAUSED` and is rewound for replay, while a separate completion latch retains the fact that the song has finished and whether the session was playing. If a later scope change exposes a successor, the service completes that deferred handoff without mistaking the rewound position for a mid-song pause. A completion callback already queued on the main thread retains its generation while the new scope is committed, then resolves against that scope. Scope changes also preserve the generation of an existing `PAUSED` or `READY` player when that player remains current: pausing does not release the MediaPlayer or replace the generation captured by its completion listener. If the new scope requires a different track or an empty-player state, the normal replacement or teardown path advances the generation. Explicit resume or seek clears the completion latch. `READY` is reserved for a prepared song that has not started.

The service publishes immutable `PlaybackSnapshot` and `PlaybackWindow` values. A snapshot describes the service's playback state; a window describes the previous, displayed, and next song paths used by the album-art carousel. UI components consume these publications and send playback commands to the service.

The accepted `PAUSED` snapshot supplies the frozen seek position. `MusicPlayer`'s periodic progress writer updates the seek bar and elapsed timer only while the snapshot is `PLAYING`; entering pause also invalidates any in-flight MediaPlayer position read so an older sample cannot replace the committed position.

Normal client initialization uses the explicit `ACTION_INITIALIZE` service action. It restores the last committed, ordered full-playlist snapshot from local preferences immediately, then requests background library reconciliation; it is not misclassified as a system sticky restart. A null start intent follows the same snapshot-first restoration for process reclamation. The snapshot is a startup checkpoint, not a second authority: `MusicService` owns the live full, scoped, and current playlists and persists each committed full-playlist change. Background reconciliation validates the database-backed library and submits the resulting delta through the service, without making the visible playlist wait for that work. A readable saved song is prepared from the restored queue while reconciliation runs.

The service maintains three playlist projections:

- **Full Playlist** — the service's ordered library view.
- **Scoped Playlist** — Full Playlist filtered by the active `PlaybackScope`.
- **Current Playlist** — the active queue, including current or pending grace-period songs when required to complete a transition.

The current song may finish its existing playback when it leaves the active scope, including when that change leaves the scope empty. Its Grace Period retention does not change its favorite metadata or make it a member of the scoped playlist. While that out-of-scope song remains the display identity, `MusicService` publishes it with no carousel neighbours. The scoped peek helpers may still use the first eligible song as a transport fallback, but that fallback is not an artwork neighbour. Once playback commits the actual replacement, the new window names that target and its real neighbours.

`MusicService` derives the scoped and current projections from the full list. Song identity is path-based. A list index is meaningful only within the exact list snapshot from which it came.

### Library and persistence

`MusicLibrary` owns the selected imported-folder set and reads imported songs and Loose Tracks from local storage and the database. Its shared, idempotent folder-registration operation deduplicates exact URIs and resolved folder paths across the independent library instances used by Activities and the service. It provides library snapshots to the service and to library-management surfaces. `PlaylistManager` scans registered folders and commits imported-song discovery and loose-track source promotion; the library then exposes the reconciled projection. Imported and loose records use normalized file-path identity, so a song discovered inside an imported folder no longer remains a Loose Track or appears twice in the full-library projection. `MusicLibrary` does not own playback state or the active playback queue.

`SongDatabase` stores song records and metadata associated with imported and loose local files. `SharedPreferences` stores application preferences such as playback scope, sort mode, theme, language, and playback settings.

`PlaylistManager` coordinates folder scans, playlist updates, and genre enrichment. A completed scan commits imported-song discovery and loose-track cleanup together through `SongDatabase`; when a discovered path already has a Loose Tracks row, reconciliation promotes that stored record—including its user-edited metadata and favorite state—before deleting the loose source. Reconciliation normalizes path identities before applying imported-folder ownership and collapses equivalent-path duplicates. Incomplete or superseded scans do not commit a partial ownership change. `StorageObserver` watches supported audio-library locations during normal app use and requests the established synchronization flow when relevant changes are detected. Folder registration does not itself start a scan: Folder Manager deliberately stages multiple granted folders until the user activates **UPDATE**. Metadata Editor is the exception for a verified containing-folder grant: it promotes only the known target song, without scanning other staged folders.

Absolute filesystem paths remain the canonical song and folder-membership keys. A SAF content URI is an access reference, not proof that a document is the same song as an arbitrary path: the Metadata Editor associates a selected URI with an existing song only when the path resolves from that URI or the database already stores that exact URI-to-path association. Display-name and file-size similarity are not identity checks. Folder URI resolution is shared through `StorageAccessHelper`; when a folder cannot be resolved to a filesystem path, scanning skips it rather than guessing from a potentially duplicated folder name. Folder-to-file checks enforce directory boundaries, and MediaStore `LIKE` queries escape literal `%`, `_`, and backslash characters in folder paths. The database's file-change cache records the filesystem modification timestamp and file size, not process uptime.

Folder Manager's custom location selector is implemented by `StorageBrowser`, which uses the existing `READ_MEDIA_AUDIO` or legacy audio-media permission to discover music-containing directories through MediaStore across attached external storage volumes. The primary shared-storage root remains available as a starting point even when the media index is empty or unavailable. This discovery is navigation assistance, not folder authorization: selecting a directory launches `ACTION_OPEN_DOCUMENT_TREE`, and the browser supplies an `EXTRA_INITIAL_URI` hint when the selected shared-storage path maps to the platform's external-storage document provider. Android and the provider decide whether that initial location can be opened and issue the actual tree grant only after the user confirms a folder in the system picker. `StorageAccessHelper` persists the returned tree URI and only the permission flags actually granted. `MusicLibrary` registers the granted location as an imported folder, deduplicating it against existing URI and path identities. The folder is acknowledged and staged; no scan starts until the user activates **UPDATE**. `StorageAccessHelper` also retains compatibility with previously saved app-owned MediaStore location identities. Only directories containing indexed music are discoverable as child rows in the browser; empty or non-indexed directories can still be reached if Android opens the system picker at a suitable location.

`StorageBrowser` is the app-owned navigation and selection surface used by Folder Manager and Metadata Editor's SELECT trigger. It has separate folder and audio-document modes. It discovers directories containing indexed audio through MediaStore, retains the primary shared-storage root as an entry point when discovery is empty, and navigates provider-backed locations through `TreeGrantReader` using provider-issued document IDs. `BrowserAdapter` renders location, directory, and audio-document rows; selectable audio rows use the same scale press-and-return animation as preset and theme selection. Location headings, hints, and counts use the localized concept of locations without adding a storage qualifier. Search filters the browser's current directory without changing the underlying entry snapshot. The path bar, sort header, and row list are presentation state owned by the browser Activity.

Folder mode lets the user navigate to a location and then opens Android's `ACTION_OPEN_DOCUMENT_TREE` picker. Audio mode allows a provisional audio-document selection: an existing persisted tree grant is reused to resolve and return the exact document when possible; otherwise the browser requests a grant for the containing folder and verifies the returned tree grant and provider document before returning the provisional target. `EXTRA_INITIAL_URI` is only a best-effort starting-location hint, never proof of permission or document identity. Android and the provider remain authoritative for grants and document IDs. `StorageBrowserHelper` centralizes initial-location construction and exact target/grant resolution, while `StorageAccessHelper` owns persisted permissions and path-to-tree mappings. Metadata Editor's MODIFY route deliberately bypasses `StorageBrowser` and opens its direct native SAF permission workflow.

Storage Browser sorting is local to its current directory. Both modes support NAME A-Z, NAME Z-A, OLDEST, and NEWEST; audio mode additionally supports TYPE A-Z and TYPE Z-A. Type sorting groups audio documents by the lowercase filename extension, puts entries without an identifiable extension after entries with an extension, and keeps filenames A-Z within each extension group. Directories remain ahead of documents. Sort-mode changes use `ToastManager` for the localized sort toast and keep the shared overlay visible for at least 500 ms and until the rendered list settles. The browser's saved state preserves navigation and the active sort mode across Activity recreation, while folder mode rejects audio-only sort modes. In audio mode, the provisional selection is restored by provider document identity after sorting, including its new scroll position when it remains in the filtered list.

### Playback presentation

`MusicPlayer` binds to `MusicService`, accepts playback snapshots, and renders the current player state. Its transport controls, seek bar, repeat and shuffle controls, favorite action, and incoming-file handoff all communicate with the service.

For a change of current song while the artwork viewport is visible, transport and seek state may reflect the latest accepted service snapshot immediately, but the title and artist remain associated with the outgoing display until the carousel settles on the matching `PlaybackWindow`. The carousel retains the outgoing artwork while the incoming path is being decoded. It starts the reveal or swipe commit only after that path has a final artwork result: a decoded bitmap, or a completed decode confirming that no usable artwork is available. A read or decode failure is not a no-art result. There is no elapsed-time fallback that reveals a placeholder while decoding is still pending. When the artwork viewport is hidden by adaptive landscape or split-screen layout, song information follows the latest service snapshot immediately; the carousel retains its pending artwork transition and resumes it when the viewport is measured again. The final fallback artwork and matching song information are presented together whenever the artwork surface is visible.

At startup, `MusicPlayer` waits until runtime permissions and the battery-optimization request are resolved before starting player restoration and displaying the persistent “Just a moment” message. `MusicService` restores the saved playlist snapshot and last song immediately, then reconciles library changes in the background. The message remains active until the service publishes a prepared or active playback state (`READY`, `PAUSED`, or `PLAYING`), or explicitly reports that initial restoration completed with no song. The service's initial unresolved `IDLE` state is not treated as completion.

`AlbumArtCarousel` consumes `PlaybackWindow` publications. It owns artwork presentation, decoding requests, gesture handling, and transition animation. Unresolved destination artwork gates both automatic reveals and user-initiated swipe commits; a pending commit retains its intended direction and dispatches the playback request after the artwork result is available. It does not own playlist order or a playback index. During a Grace Period, the carousel may keep already-rendered outgoing neighbour images visible while the service window publishes null neighbour paths; those retained images are local presentation only and cannot be swiped to or dispatched as transport targets. When the service commits a replacement that was not a neighbour in the outgoing window, the carousel reveals that actual target directly instead of sliding through a provisional scoped item. `AlbumArtCache` shares decoded artwork between presentation surfaces.

`NotificationController` applies notification and media-session state as a coherent snapshot. When the current song path changes, it retains the previously committed metadata, artwork, and transport state until the new snapshot reports a final artwork result. A final result may contain a bitmap or confirm that no usable artwork exists; only then is the new song state published. An authoritative no-song service state may clear the notification.

`PlaylistActivity` binds to the service and renders `getCurrentPlaylist()` as a searchable, sortable list. `SearchHelper` owns the themed search field, query interaction, keyboard and focus behavior, clear and submit actions, search presentation, and the existing single-instance activation guard. Whenever search is active, `SearchHelper` hides the normal Playlist toolbar and presents the themed search field in its place, in both ordinary and constrained windows. Closing search restores the toolbar. The search bar retains the toolbar-equivalent vertical footprint across orientations and window sizes, so the presentation does not depend on window-mode detection or keyboard-driven resizing. The themed in-app field remains the only search interface; Android supplies only the soft keyboard, with fullscreen extract UI disabled so the IME cannot replace the themed field. `PlaylistActivity` passes the service-owned current playlist to `SearchHelper` for filtering by title, artist, album, and genre. The Activity applies a preliminary display sort while the sort overlay is visible, then applies the authoritative service playlist when `MusicService` publishes its explicit sort-completion event. It keeps the overlay until adapter updates and rendered row geometry are stable; row animations are suspended during the sort so no reorder animation continues after dismissal. The helper does not own playlist data, sorting, or playback state. Selecting a row sends a path-based play request to the service. Library discovery progress is not a playlist snapshot and does not insert individual discovered songs into this list. `MusicService` publishes a queue revision separately from its frequent playback snapshot revision: playback transitions update the selected row, while membership or order changes trigger a complete list refresh. While a sort is active, intermediate queue revisions are deferred until the authoritative sort commit is published, preventing a second refresh from rearranging rows after the overlay disappears. During folder synchronization, the Activity defers queue refreshes until the completed service playlist is published, so discovery does not appear as individual rows. Favorite changes are staged locally and committed through `MusicService` before a sort is requested or the Activity pauses, so a sort cannot rebuild the service playlist from stale favorite flags. File-availability checks run away from the UI thread; detected unavailable paths are removed from the displayed list and submitted to the service for queue reconciliation. The service persists the ordered full-playlist checkpoint after committed queue changes; scoped and current queues are derived from that checkpoint and the active scope.

### Library management

`FolderManager` uses a `MusicLibrary` instance for folder rows, folder counts, Loose Tracks, and scope-filter data. It requests folder grants and presents the imported-folder projection, but it does not own imported-folder registration or song reconciliation. A newly granted folder is registered through `MusicLibrary` and acknowledged immediately; it is not scanned until the user activates the explicit UPDATE action. This lets users stage multiple locations before one coherent scan. `MetadataEditor` follows the same registration path when a verified containing-folder grant is used to resolve its existing target song. If that song was previously a Loose Track, `PlaylistManager` promotes only that known database record into the imported-song table, preserving its path identity, metadata, and favorite state. It does not scan other registered folders that may still be staged. `StorageAccessHelper` owns persisted storage permissions and path-to-tree mappings. Full folder scans are coordinated by `PlaylistManager`; its scan heartbeat maintains the operation-owned persistent folder-sync toast while a scan is active, independently of the Folder Manager Activity lifecycle. Song-discovery progress is also published through `BroadcastTranslator`, allowing whichever Activity is visible to update the toast even after the initiating Activity is destroyed.
`FolderManager` launches `StorageBrowser` in folder mode and stages the returned folder grant through `MusicLibrary`; its explicit UPDATE action remains the only full folder scan. `MetadataEditor` launches the browser in audio mode only for SELECT. MODIFY deliberately uses its direct native SAF permission workflow. When a new containing-folder grant is returned, `StorageBrowserHelper` validates the target and `StorageAccessHelper` persists the actual grant; Metadata Editor then registers the folder and promotes only the verified target song. `BrowserAdapter` owns row presentation only; it does not register imported folders or own metadata workflows.

`PlaybackScopeDialog` receives the current scope, folder rows, and a library projection from `FolderManager`. It presents the seven scope modes and their filters. Its count uses the same `PlaybackScope.matches(Song, Set)` rule used by the service. The dialog returns the selected immutable scope through its listener; `FolderManager` submits that value to `MusicService`.

### Audio effects

`EqualizerActivity` presents band levels, presets, bass boost, surround, pitch, and speed controls. `EqualizerManager` owns the equalizer configuration and native effect objects. Its sixty preset curves are level-centred within a gentle ±3 dB range, defined at ten standard octave centres from 31.5 Hz to 16 kHz, and mapped logarithmically to the centre frequencies reported by the active device, preserving their tonal shape when band counts differ. `MusicService` owns the audio session and coordinates effect attachment and playback-parameter application.

`PresetDialog` presents preset choices and returns the selection to `EqualizerActivity`. It does not own the audio session.

### Metadata editing

`MetadataEditor` reads and writes tags, lyrics, and embedded artwork for the file identified by its launch target. It resolves the target path and URI together, loads metadata asynchronously, and binds to `MusicService` when it needs to determine whether the edited file is the current playback song.

When launched from `MusicPlayer`, the editor target comes from the service's current display-song snapshot. A SAF-selected file is associated with its own editing transaction and URI.

`MetadataReader`, `MetadataWriter`, `CharacterMapper`, and `StorageAccessHelper` provide tag access, file writing, fallback metadata interpretation, and document access support.

### Theme, language, and dialogs

`ThemeManager` and `LanguageManager` own the selected theme and locale. `ThemeHelper` applies theme colors to views; `LayoutHelper` and `ScreenOrientationHelper` provide shared layout and window measurements.

`ThemeDialog` and `LanguageDialog` return selections through listeners. The hosting Activity or dialog applies the selection through the relevant manager and updates its presentation. `CreditsDialog` displays project information. `PresetDialog` handles equalizer preset selection. `PlaybackScopeDialog` handles playback-scope selection.

### Application services and communication

`LlamaMusicPlayer` initializes application-wide facilities. `BroadcastTranslator` coordinates package-scoped Android broadcasts and typed in-process events delivered through greenrobot EventBus. `NavigationController` coordinates navigation actions and button groups. `NotificationController` publishes media-session and notification state. `BluetoothReceiver` translates supported headset events into service commands.

`ToastManager` presents transient and persistent progress messages. `OverlayManager` coordinates blocking dim-and-spinner overlays for operations that require them, such as metadata reads and playlist sorting. For sort-button operations, it waits for adapter updates, scrolling, pending layout, and visible row geometry to remain stable across consecutive checks before releasing the overlay. `PlaylistActivity` suspends row animations during sorting, and `MusicService` marks its authoritative sort commit so the final list order is applied before the overlay can disappear. Folder updates use non-blocking progress feedback and NavigationController button state instead. `PermissionChecker` and `StorageAccessHelper` centralize access checks and storage grants.

### Internal event channel and command delivery

`BroadcastTranslator` coordinates two internal event paths: package-scoped Android broadcasts and typed in-process events delivered through greenrobot EventBus. Internal broadcasts set the application package explicitly and use the app-defined signature-level `com.ark.llama.permission.INTERNAL_BROADCAST` permission. Receivers enforce that permission and, on Android 13 and later, are additionally registered as `RECEIVER_NOT_EXPORTED`. EventBus registration and posting are delegated through the same translator so components use a consistent event boundary.

These event paths carry notifications and requests; they do not replace the bound-service interface or service-owned state. Playback state remains authoritative in `MusicService`, and clients reconcile their presentation from service snapshots and service-owned playlist data rather than treating event payloads as an independent playback state.

Playlist refresh requests use the single `BroadcastTranslator.ACTION_REFRESH_PLAYLIST` action (`REFRESH_PLAYLIST`). `PlaylistManager.ACTION_PLAYLIST_REFRESH` is an alias of that constant, so producers and consumers share the same action value instead of maintaining separate spellings.

### Seek interaction

`MusicPlayer` keeps intermediate seek-bar drag updates local to the presentation: it updates the elapsed-time label while the user is dragging, but does not send each progress change to `MusicService`. When the user releases the seek bar, it submits one final seek position. `MusicService` serializes the request through its main/player execution paths, updates the committed position and playback checkpoint, and publishes the resulting playback snapshot. If a seek arrives while the player is `PREPARING`, the service retains it as a pending seek and applies it through the existing preparation flow. This reduces redundant MediaPlayer operations and snapshot/persistence traffic without moving playback authority into the Activity.

## Activity and dialog ownership

| Surface | Reads or presents | Commands or returns |
|---|---|---|
| `MusicPlayer` | Service playback snapshots and playback window | Play, pause, seek, next, previous, repeat, shuffle, favorite, incoming song |
| `PlaylistActivity` | Service current playlist and current song | Path-based play, favorite updates, sort selection, unavailable-path reconciliation |
| `SearchHelper` | Playlist search controls and current query | Search presentation, keyboard interaction, filtered matches and query changes to `PlaylistActivity` |
| `FolderManager` | `MusicLibrary` imported-folder and Loose Tracks projections; service playback scope | Request folder grants, present imported folders, explicit rescan/cleanup, scope application |
| `StorageBrowser` | MediaStore-discovered music locations; persisted SAF tree documents | Storage navigation, exact document selection, verified grant handoff |
| `MusicLibrary` | Persisted imported-folder identities and library/database projections | Idempotent folder registration/removal and reconciled library snapshots |
| `BrowserAdapter` | MediaStore location rows or SAF document entries | Location, directory, and audio row presentation |
| `EqualizerActivity` | Equalizer configuration and service audio-session state | Effect settings and playback parameters |
| `MetadataEditor` | Metadata for its launch target and service state for current-song checks | File metadata and artwork writes |
| `PlaybackScopeDialog` | Scope options and library-derived counts | Selected `PlaybackScope` through its listener |
| `ThemeDialog` | Available theme choices | Selected theme through its listener |
| `LanguageDialog` | Available locale choices | Selected locale through its listener |
| `PresetDialog` | Available equalizer presets | Selected preset through its listener |
| `CreditsDialog` | Project credits | Dismissal |

Dialogs are presentation and selection surfaces. They do not own playback, library, audio-session, theme, or language state.

## Threading and lifecycle

UI state is applied on the main thread. Filesystem traversal, metadata reads, artwork decoding, and library work use their designated executors. MediaPlayer operations are serialized through the service's player execution context. Asynchronous results are checked against their request, generation, path, or lifecycle identity before they are applied.

Activities bind and unbind from the service according to their lifecycle. Service-owned playback continues independently of an individual Activity instance. Activity callbacks update that Activity's views; they do not define service lifecycle or queue ownership.

## Core data flow

1. `MusicLibrary` supplies local-song data from the database and selected folders.
2. `MusicService` commits the full list and derives the scoped and current playback queues.
3. `MusicService` publishes a `PlaybackSnapshot` and `PlaybackWindow` for the current playback state.
4. `MusicPlayer`, `PlaylistActivity`, notifications, and the carousel render those service-owned values.
5. User actions are sent to the owning service or manager; UI surfaces do not directly operate the media player.

## Source-tree responsibilities

The Java source tree is kept directly in `com.ark.llama`; the application does not split these classes into Java subpackages.

| Area | Source classes | Responsibility |
|---|---|---|
| Application and playback | `LlamaMusicPlayer`, `MusicService`, `MusicPlayer`, `Song`, `PlaybackSnapshot`, `PlaybackWindow`, `PlaybackScope` | Application initialization, playback authority, player interface, song data, immutable playback publications, and scope definition. |
| Artwork and media presentation | `AlbumArtCarousel`, `AlbumArtCache`, `NotificationController`, `BluetoothReceiver` | Artwork decoding and transitions, shared artwork caching, notification and media-session presentation, and headset event handling. |
| Library and playlists | `MusicLibrary`, `PlaylistManager`, `SongDatabase`, `PlaylistActivity`, `PlaylistAdapter`, `FolderManager`, `FolderAdapter`, `StorageBrowser`, `BrowserAdapter`, `StorageBrowserHelper`, `TreeGrantReader`, `StorageObserver`, `StorageAccessHelper` | Local library snapshots, database persistence, folder scanning, app-owned storage navigation and selection, SAF document resolution and access, playlist presentation, and storage-change synchronization. |
| Metadata | `MetadataEditor`, `MetadataReader`, `MetadataWriter`, `CharacterMapper` | Metadata editing workflow, tag and artwork reading and writing, and fallback character interpretation. |
| Audio effects | `EqualizerActivity`, `EqualizerManager`, `PresetDialog` | Audio-effect controls, audio-session effect configuration, and preset selection. |
| Appearance and dialogs | `ThemeManager`, `ThemeHelper`, `ThemeDialog`, `LanguageManager`, `LanguageDialog`, `CreditsDialog` | Persisted theme and locale selection, shared view styling, and project credits. |
| Navigation, events, and interaction support | `BroadcastTranslator`, `NavigationController`, `SearchHelper`, `SingleInstanceGuard`, `ToastManager`, `OverlayManager`, `PermissionChecker`, `EdgeScrollHelper`, `LayoutHelper`, `ScreenOrientationHelper`, `WindowHelper`, `FontAwesome` | Typed event delivery, navigation state, playlist search, guarded single-instance actions, progress and overlays, permission checks, scrolling, layout and window support, and icon rendering. |

The resource tree contains the six activity layouts and reusable row layouts, drawable and animation resources, shared values and dimensions, the seventeen localized string sets, and the platform locale configuration. Bundled assets contain the Font Awesome font and third-party license texts.
