# Architecture

This document describes how Llama Music Player is organized, why certain decisions were made the way they were, and where the seams are.
It is written for someone reading the source for the first time, and for the author's own future self.

The app is arranged as the systems of a human body.
That is not a decoration.
It is how the class structure was decided: when a new system was needed, the question asked was *what part of the body would do this job?*, and the answer decided which class would own the fact and which class would be allowed to read it.
The rest of this document uses the same scheme, because using a different scheme would describe a codebase the author did not build.

The Java source is in `app/src/main/java/com/ark/llama`; layouts, drawables, dimensions, strings, and locale configuration are under `app/src/main/res`.

---

## The four principles

Every rule in the codebase is a consequence of one of these four.
When a new case arrives that the existing patterns do not cover, these are what decides it.

**One writer per fact.**
Every piece of state has exactly one method that writes it.
Every other method reads it.
The media session has one writer, `NotificationController`.
The current language has one writer, `LanguageManager.setLanguage`.
The decoded bitmaps have one owner, `AlbumArtCache`.
The favorite column has one writer on an existing row, `SongDatabase.setFavorite(String, boolean)`.
The active playback scope has one writer, `MusicService.setPlaybackScope`.
The audio focus flags (`mHasAudioFocus`, `mIsDucked`) have one writer, `MusicService.handleAudioFocusChange(int)`.
The process-wide broadcast registration has one writer, `BroadcastTranslator.start()`.

**One shape per role.**
A class that plays a role — singleton, state machine, ticker, safely-suffixed helper, state listener — has the same shape it has in every other class.
The role determines the shape, not the class.
Every singleton with no construction-time side effects uses the same double-checked locking pattern.
Every safely-suffixed helper takes a nullable parameter, returns early on null, catches `Exception`, and writes the reason in a comment.
Every greenrobot subscriber uses the default `ThreadMode.POSTING` and expects to run on the main thread.

**One name per concept.**
The same concept carries the same name in every file.
`mMainHandler` is the handler bound to the main looper.
`getInstance` is the singleton accessor.
`*Safely` is the "swallow the exception, the failure is not interesting" suffix.
`*Event` is the suffix for a typed event posted through `BroadcastTranslator`.
There is no second name for any of these.

**Document the why, not only the what.**
Javadoc explains the reason a method exists, the invariants it holds, and the failure modes it guards against.
The method body shows the what; the javadoc shows the why.

---

## The systems of the body

Each system below names the classes that own one kind of fact.

## The heart

`MusicService`, `PlaybackSnapshot`, `PlaybackWindow`, `AlbumArtCarousel`, `PlaybackScope`, `PlaybackScopeDialog`.

### State model

The heart is `MusicService`, and its job is to pump audio through the app.
A single `ServiceState` enum, a service-instance identity, two monotonic counters, and a two-index model (`mCurrentIndex` and `mTargetIndex`) hold every transition-related value.
State mutations run on the main thread; raw `MediaPlayer` calls run on a dedicated `HandlerThread`.
Only marshalled `Runnable`s cross between them.
The state enum is volatile because player-worker decisions, including playback-parameter application, must observe the latest main-thread state.

### Empty scope

An empty playback scope is a real state, not an empty-looking playlist that still owns a hidden current song.
Entering it tears down the active player and clears current and pending indices.
The service retains only the prior song path under a separate scope-resume preference.
When a later scope becomes non-empty, that path is selected if it belongs to the new scope; otherwise the first song in the scoped playlist is loaded.
The retained path is cleared only after a replacement song successfully prepares, so a failed preparation does not lose the restoration choice.

### The display-song rule

The heart has one method that expresses the display-song rule.
It is not a two-line accessor; it is a guarded evaluation of "which song should the carousel be sliding toward" that returns null when the answer is not yet available.

During a transition, the display song is the target.
Otherwise it is the current song.
The direct readers are `snapshotForNotification()`, the notification art prefetch, `getWindowSnapshot()`, and `getPlaybackSnapshot()`. `getPlaybackSnapshot()` captures the display song once with its metadata and the window that identifies the same path. During `PREPARING`, the display identity is the target; otherwise it is the committed current song.

A null display song is an explicit empty display identity. `MusicPlayer` applies its no-song state and `AlbumArtCarousel` clears its window; neither substitutes a locally remembered song for the service's empty state.

### Lifecycle boundaries

A full library reset is different from a temporary null snapshot: the service transitions to `IDLE` and the controller cancels the playback notification.
Teardown also advances the controller's committed-generation barrier to the service's current generation.
This matters because a notification commit from the song that was playing can already be queued on the main thread when reset occurs.
Without the barrier, clearing the rendered snapshot alone would let that older commit pass generation filtering and recreate the stale notification.

Task removal is a separate lifecycle boundary from a library reset.
`MusicService.onTaskRemoved()` distinguishes active background playback from a loaded but inactive song.
`isPlaying()` keeps the service alive for `PLAYING` and for a `PREPARING` transition that is committed to start.
If the state is `PAUSED` or `READY`, the service first uses the existing `NotificationController.clearPlaybackNotification()` path to remove the notification and foreground-service status, then calls `stopSelf()`.
The saved player state is retained, so closing the app task does not itself discard the paused song's restore information.

### Playback window

The service publishes one immutable `PlaybackSnapshot` containing its service-instance identity, generation and revision, display-song metadata and identity, current and target paths, play intent and actual play state, position and duration, favorite state, repeat and shuffle settings, scope identity, audio-session identity, and its `PlaybackWindow`.
`MusicService.getPlaybackSnapshot()` is used for both direct synchronization and `UPDATE_PLAYER` publication, so both routes describe the same state shape.

`PlaybackWindow` is the carousel-facing part of that snapshot: three paths — the previous neighbour, the displayed song, and the next song — plus the service-instance identity, generation, and publication revision.
The service computes it; the carousel consumes it.
The carousel holds no playlist, no index, no bitmap as primary state.

### Three-tier playlist and scope

The heart also owns the three-tier playlist.
`mFullPlaylist` is the committed library reflection plus any incoming candidate currently being validated, `mScopedPlaylist` is the same list filtered by the active `PlaybackScope`, and `mCurrentPlaylist` is the active queue — the scoped playlist plus the grace-period songs at `mCurrentIndex` and `mTargetIndex`.
`rebuildPlaylists()` is the single mutator for the second and third tiers.

`MusicService.mFullPlaylist` is the source of truth for playlist order.
A sort operation must reorder this list before calling `rebuildPlaylists()`, because the scoped and current playback queues are derived from it.
The service preserves the current and pending songs by path while rebuilding the derived queues. `setPlaylist()` removes duplicate normalized file paths before sorting, so a file represented by multiple library sources has one queue entry.

The scope itself is `PlaybackScope`: an immutable value with seven kinds — All Songs, Favorites, Loose Tracks, Specific Folders, Specific Genres, Specific Artists, Specific Albums — and four filter sets, of which exactly one is populated for the four filter kinds.
`matches(Song, Set)` is the only read.
A malformed serialized scope deserializes to `PlaybackScope.ALL_SONGS`, so a corrupted preference cannot leave the player with a scope that matches nothing.
`MusicService` persists the active scope under `playback_scope_json` and exposes it through `getPlaybackScope()` and `setPlaybackScope(PlaybackScope)`; the latter is the single writer of the fact.

`PlaybackScopeDialog` is the UI through which the scope is chosen.
It presents the seven modes as a single flat list and expands the selected mode's filter list below its row.
The header reads `SCOPE MODE: <label>` and carries a live count of the songs the current selection would yield, computed through the same `PlaybackScope.matches(Song, Set)` matcher the service uses to build the playlist.
Because the dialog and the service share one matcher, the number the dialog shows and the queue the service plays cannot disagree. The dialog loads imported songs and valid loose-track records from their respective tables; loose-track paths are normalized, deduplicated, and excluded when an imported folder owns the same file.
The dialog does not bind `MusicService`; it returns the selected scope through `OnScopeAppliedListener`, and `FolderManager` broadcasts it under `APPLY_PLAYBACK_SCOPE`.

Every playback destination is evaluated against `mScopedPlaylist`, not the grace-period-extended `mCurrentPlaylist`.
The grace-period entries keep the current and pending songs alive while a scope changes; they do not become candidates for manual Next or Previous, automatic completion, prepare-failure recovery, player-error recovery, or stall recovery.

Incoming playback has a separate admission gate. `MusicPlayer` resolves the incoming path and creates its metadata object, then hands the song directly to `MusicService`; it does not write a new Loose Tracks record or wait for a library refresh. The service temporarily includes the candidate in its path-based queue and runs the ordinary MediaPlayer prepare/start sequence. Only a successful start confirms admission to `PlaylistManager`. A failed candidate is removed from the temporary queue and receives no new database record. If no previous song has been established, the service resolves the saved song or the first readable song in the active playback scope and only publishes an empty-player state when that scope has no playable songs. Existing library songs use the same direct playback handoff without being re-inserted.

The saved playback anchor is resolved on a dedicated restore worker, separate from the serialized library executor. The service prepares that single song first; full-library discovery and reconciliation continue independently and merge by path without displacing the active prepare or committed song.

An asynchronous prepare is identified by its song path, not by the numeric index captured when it began. Playlist replacement can reorder or remove entries while MediaPlayer is preparing or starting; each callback resolves the path against the current playlist before committing state. A removed current or target path invalidates its index, and recovery selects a surviving scoped path rather than reusing an obsolete position.

The two-index model carries one invariant the completion path depends on: a handoff is only real while `PREPARING`.
While `PLAYING`, the target must equal the current song.
Any rebuild while `PLAYING` re-establishes that invariant, it is not assumed.

### Audio focus

The heart also owns the audio-focus record.
A loss that interrupts a live transition is written once, as an `Interruption`, and a subsequent loss of a different kind does not overwrite it.
A successful resume clears the record, and a later `AUDIOFOCUS_LOSS` replaces a stale `TRANSIENT_LOSS` record with a `PERMANENT_LOSS` one.
The record is cleared by every user-initiated transition and by a transition to idle.

A hardware volume press while the player is backgrounded does not take audio focus from an app that is playing.
The volume-raise path, the Bluetooth volume remap, and the media-session `onPlay` callback all require the service to already hold focus.

The audio-focus request the service issues for a resume is `AUDIOFOCUS_GAIN_TRANSIENT`.
A resume of a paused track is a bounded interruption of whatever was playing; the permanent request the service uses to acquire focus on first playback is unchanged.

### The window, the carousel, and the audio session

When a song restarts under repeat-one, the three paths the window carries are unchanged.
What has moved is the generation, and what the service has set alongside it is a restart flag.
The carousel sees the fresh generation, reads the flag, and knows that the song it was already showing has begun again rather than that a different song has taken its place.
It runs a small nudge out to the neighbour and returns.
The carousel does not know what repeat-one is.
It reads a number and a boolean, and responds to what they say.

`AlbumArtCarousel` is the pulse that shows the transition on the album art.
It has seven states — `IDLE`, `DRAGGING`, `COMMITTING`, `AWAITING_SNAPSHOT`, `RESTARTING`, `REVEAL_PENDING`, `REVEALING` — and each one describes a distinct phase of a transition.
Nothing is left over.
Nothing is missing.

`MusicService` owns the active audio session and its effect lifecycle.
Attachment and release are serialized with player operations; `EqualizerActivity` observes the published session identity and requests service-side attachment when it reconnects.
Foreground promotion follows playback state, not the visibility of `MusicPlayer`, so an activity recreation does not interrupt a session that is still playing.

A transition creates a new player, and a new player starts with default `PlaybackParams`.
`onPrepared()` attaches through `EqualizerManager.attachToAudioSession()` on the player thread, which snapshots and restores the current equalizer state across the session change.
Attachment and release share that serialized worker; `EqualizerActivity` requests service-side attachment and never attaches a native effect itself.
Playback parameters are applied on the player thread before `start()` and in the READY branch. The playback state read by that worker is volatile, so an externally requested tempo or pitch change is not gated by an out-of-date PAUSED value.

`MusicPlayer` renders title, artist, favorite state, transport controls, seek-bar state, and timing from the accepted `PlaybackSnapshot` service epoch, generation, and revision.
`AlbumArtCarousel` adopts the `PlaybackWindow` carried by that same publication and decodes/animates artwork for its paths.
The service epoch distinguishes a recreated service from delayed publications belonging to its predecessor, even when the new service's generation and revision counters start again at zero.
The periodic time display continues pulling service snapshots during seeks and carousel animations, but suppresses position writes while either interaction is active. It refreshes position only while the service reports the exact epoch, generation, and revision already adopted by the player; it never falls back to the outgoing song's duration during `PREPARING`.
During `PREPARING`, the target song is displayed, timing is zeroed, and seeking is disabled until the target is prepared.

### Library reset, step by step

A full library reset is an ordered playback teardown followed by a scope and library-state reset.
The `LIBRARY_RESET` handler first invalidates pending playback work by advancing the start token and transition generation.
It then queues `releaseMediaPlayer()` on the player thread and continues the reset on the main thread only after that stop/reset/release operation completes.
Before changing scope preferences or playlist fields, the service calls `NotificationController.clearPlaybackNotification()`.
Only after the player and notification have been torn down does the handler remove the three scope preferences, reset `mPlaybackScope` to `PlaybackScope.ALL_SONGS`, empty the three playlists, and call the existing `stopCompletely()` path.

The Music Player's `applyNoSongState()` also clears the timing projection: it disables the SeekBar, restores its neutral range and zero progress, and sets elapsed time and duration to `00:00`.

### Scope change and handoff

A scope change is a playlist rebuild, not a new playback command.
`MusicService` captures the current song's successors from the old `mScopedPlaylist` before `rebuildPlaylists()` replaces the derived queues.
The current song takes priority if it still belongs to the new scope.
Otherwise the first old-list successor that survives becomes the replacement.
If none of the old successors remains but the new scope is non-empty, the first song in the new scope is the recovery destination.
An empty scope is the only scope-handoff case that tears playback down to idle.
Repeat-one repeats an eligible current song; it does not extend the grace period or override scope membership.

### Playlist refresh

`PlaylistActivity` treats row positions as disposable across a refresh.
`onUpdatePlayerEvent()` rejects older generations, updates the path identity, highlights only a path found in the current display list, and schedules the 500ms refresh for generation advances and restart-marked transitions.
The service remains the authority for playback identity and order; the activity only projects that state into its display list.

## The lungs

`PlaylistManager`.

The lungs breathe life into the playlist.
Folder scans, genre loads, and library resets are all `PlaylistManager`'s job, and each of the three is an operation on the `NavigationController` stack that declares its own liveness window.
The reset operation has a write barrier, an invalidation broadcast, and a completion signal, and its structure follows four rules: one owner, one write barrier, one invalidation broadcast, one completion signal.

The `TRIGGER_GENRE_LOADING` stem is a `TriggerGenreLoadingEvent` posted by `BroadcastTranslator` and consumed by a single `@Subscribe` method on the manager.
Genre candidates are counted before a progress overlay is shown; a playlist refresh with no pending metadata work does not display a zero-progress overlay. Folder scans, database reconciliation, and genre extraction are serialized on the manager's worker. Service-side library refreshes use a dedicated worker and generation token so an older result cannot replace a newer playlist.
The subscribe/unsubscribe pair is wired to the singleton's lifecycle — the private constructor and `shutdown()` — rather than to an activity lifecycle, because the manager is not an `Activity`.

## The nervous system

`MusicPlayer`, `BroadcastTranslator`, `NavigationController`.

The nervous system has three parts.

`MusicPlayer` is the brain — the main surface, coordinating everything the user sees.
It sends playback commands to `MusicService` and renders only the latest accepted `PlaybackSnapshot`; it does not infer the current song from the committed index while a target is preparing.
The transport glyphs, favorite state, seek range, elapsed time, and title/artist all come from that same publication.

`BroadcastTranslator` is the spinal cord.
Every in-process broadcast the app uses goes through it, so no class needs to know where the other classes are.
It is registered once at process start, one receiver per stem, one typed event on the way out, one subscriber per event on the way back.
In-process event delivery is provided by greenrobot EventBus, delivered through `BroadcastTranslator`.

`NavigationController` is the peripheral nerves.
It enforces *declared liveness*.
Each operation announces how often it will heartbeat and how many missed heartbeats it tolerates.
The controller does not guess.
It reads the declaration and enforces it.

The brain also owns the album-art gesture classifier.
A single touch on the album-art container is classified on its first significant move into `TOUCHED`, `CAROUSEL`, `VOLUME`, `PLAYBACK`, or `CANCELLED`.

## Memory

`MusicLibrary`, `SongDatabase`, `AlbumArtCache`, `Song`.

Memory is split by lifetime.
`MusicLibrary` is the working memory — the songs loaded for this session.
`SongDatabase` is the long-term memory, holding two tables with identical schemas: `songs` for imported folders and `loose_songs` for tracks opened from other apps.
A completed folder scan reconciles both tables in one transaction: imported paths belong to `songs`, existing files outside imported folders may remain in `loose_songs`, and missing files belong to neither table. A path present in both sources is retained only as an imported song. An empty successful scan is a valid result; an incomplete or permission-denied scan does not replace the last committed library. A user-requested loose-track clear is part of the same successful commit rather than a separate pre-scan deletion.
`MusicLibrary.refreshCache()` validates both sources before publishing its in-memory projection, and performs database and filesystem work on a worker thread.
Reads resolve column indexes once per query and reuse them across rows.
`AlbumArtCache` is the visual memory — the decoded bitmaps, held process-wide because a bitmap is a fact about a song, not a fact about a screen.
`Song` is a single memory: one song and its facts.

## The senses

`EqualizerManager`, `StorageObserver`, `CharacterMapper`.

`EqualizerManager` is the ears.
It owns the audio effect objects and the persisted settings.
SharedPreferences are the authoritative store; getters read what setters wrote, regardless of any rounding the underlying effect applies.
Audio-effect attachment and restoration run off the UI thread, and its public API is synchronized.
Pitch and speed are user preferences, not per-track state.
`attachToAudioSession()` snapshots and restores the current preset, band levels, bass boost, surround, pitch, and speed, so a later read returns the user's values, not defaults.

`StorageObserver` is the listening.
It observes the audio MediaStore URI and committed selected document-tree URIs. Changes are debounced and request a silent library reconciliation; the completed result is then published to MusicService through the normal playlist-update event. Selecting a folder only stores its permission. A newly selected tree becomes observable after the user completes Folder Manager Update, so folder import alone does not start a scan. Observer registration and cancellation are lifecycle-safe, and removed folder selections are no longer observed.
MediaStore image/video collections and writes outside the selected trees do not trigger the audio-library workflow.

`CharacterMapper` is the reading.
When a tag is absent, unreadable, or carries a recognized placeholder value, the parser produces a canonical value in the app's current language, resolved from a string resource at the moment it is needed.

## The reflex arc

`BluetoothReceiver`.

A reflex arc is a small circuit — a sense, a nerve, a muscle, no brain in the loop.
`BluetoothReceiver` is exactly that.
When a headset or A2DP profile connects or disconnects, the receiver broadcasts a pause request that `MusicService` consumes.
The service owns the pause because the service owns the audio, and the pause fires whether or not the player activity is alive.
The receiver stays a manifest receiver, and the service's consumption of its pause request is now a `BluetoothPauseEvent` posted by `BroadcastTranslator`.

## The hands

`MetadataEditor`, `MetadataReader`, `MetadataWriter`, `StorageAccessHelper`.

The hands are what modify the music files.
`MetadataEditor` is the activity that shows the two hands — VIEW MODE reads, EDIT MODE writes.
`MetadataReader` is the reading hand, pulling tags out of a file.
`MetadataWriter` is the writing hand, putting tags back without corrupting the file: copy, backup, edit, verify, copy back.
If any step fails after the backup, the original is restored.
The result of the write is an eight-value status enum.
`StorageAccessHelper` is the grip — holding the permissions that let the hands reach the files.
In VIEW MODE the fields truncate with an ellipsis. In EDIT MODE the fields scroll again. File info is never edited, so it is always truncated.

## The voice

`ToastManager`, `NotificationController`.

The voice speaks in two registers.
`ToastManager` is the voice inside the app, holding an operation stack.
An operation is pushed with an identifier, and the stack renders the top operation's message.
Cancelling an operation is removing its entry, which is indistinguishable from an operation that completed.

`NotificationController` is the outward voice — speaking from the notification and the lock screen.
It is the sole writer of the media session's metadata *and* its playback state.
Those are two different projections of the service.
The metadata changes when a song is committed.
The playback state changes on every tick of the state machine.
The notification render is committed only after its render succeeds; an unsuccessful generation remains eligible for the next synchronization pass.

The notification's own transport buttons dispatch directly to `MusicService.onStartCommand` through `PendingIntent.getService` with the private action `ACTION_PLAY_PAUSE`, `ACTION_NEXT`, or `ACTION_PREV`.
The media session exists to receive input from sources the app cannot intercept — the lock screen, a headset, a Bluetooth button — and those still go through `ACTION_MEDIA_BUTTON`.

The voice speaks through one channel registry.
Both `ToastManager` and `NotificationController` subscribe to `THEME_COLOR_CHANGED` through `BroadcastTranslator`, not through receivers they register themselves.

## The skin

`ThemeManager`, `ThemeHelper`.

`ThemeManager` is the skin's color.
`ThemeHelper` is the skin's touch, painting every control.
One value drives every button, every seek bar, every cursor, every tinted placeholder, and the notification's own large icon.

A theme change is a rebuild, not a repaint.
`ThemeManager.setThemeColor(int)` persists the value and posts `ThemeColorChangedEvent` through `BroadcastTranslator`; every activity answers with `recreateActivity()`, every open dialog dismisses itself, and every surface is re-constructed against the persisted color.
`ThemeHelper` applies button drawable and text colors only. Owner-defined layout values are no longer overwritten.

A theme event that arrives while an activity is not visible is deferred, not dropped.
The handler records it in `mThemeRecreationPending` and the recreate runs when the activity returns — from `onResume()` for the activities whose guard is the resumed gate, from `onStart()` for `MusicPlayer`, whose guard is the started gate.
Language is deferred in `MusicPlayer` the same way.

The selected locale is reapplied after activity resume and configuration changes, and timer digits are formatted with an explicit formatter for the selected locale.

## The organs the user touches

`PlaylistActivity`, `EqualizerActivity`, `FolderManager`.

Three activities are the surfaces a user spends most of their time in.
`PlaylistActivity` is the playlist — ten sort modes, a live search, an edge fast-scroll, and a per-row heart that stages favorite changes in `PendingFavorites` and commits them in one batch on `onPause`.
Playlist sort selection is a service-owned playback fact, not merely an Activity presentation change.
When bound, `PlaylistActivity` calls `MusicService.applyPlaylistSortMode()` directly.

`EqualizerActivity` is the equalizer — ten bands and sixty presets, with every seek bar snapping to a step under a guard flag so a programmatic re-set does not re-enter the listener that performed the snap.
A pitch or speed drag notifies the service whether or not it is playing.

`FolderManager` is the folder organ — speaking Storage Access Framework, taking a persistable permission, mapping the URI to a filesystem path, and cleaning up the loose tracks when a folder is removed.
Its header carries the SCOPE button, which opens the playback-scope dialog; the dialog broadcasts the serialized scope to the service through `APPLY_PLAYBACK_SCOPE`.
In 1.8.1 `FolderManager` reads and commits scope through the existing `MusicService` Binder on service connection and Activity resume. The broadcast path remains.
`MetadataEditor` likewise reads the service playback-window snapshot and playing state through the Binder before pausing, with the one-shot broadcast as fallback until the Binder is available.

## The face

`CreditsDialog`, `LanguageDialog`, `PresetDialog`, `ThemeDialog`, `PlaybackScopeDialog`.

The face is what tells the user what the app is.
`CreditsDialog` is the front of it.
Its version header carries the VERSION label, the language button, and the version number.
`LanguageDialog` is the speaking face — picking the language.
`PresetDialog` is the equalizer's face.
`ThemeDialog` is the skin's face.

Four dialogs share one top-bar shape: the Cancel button at the start with its natural width, the title in the middle with a weight of 1, and a trailing placeholder that reserves no width.
The title is the only element that can yield, so a long translation truncates with an ellipsis rather than running under a button beside it.

All five dialogs share one window-context rule: the dialog window is attached to the original Activity context, while dialog views are built from the locale-wrapped context, wrapped in the app locale before view creation.

A theme change made from `CreditsDialog`'s picker closes every dialog on the screen — the picker, the `ThemeDialog` it opened, and the `CreditsDialog` underneath — on the same event the hosting activity recreates on.

`PresetDialog` is the one dialog whose host does not wait for a notification.
Picking a preset applies it through the manager, and the host then refreshes the band controls from the manager's current state on the same turn.
Reselecting the preset the dialog opened with applies nothing.

`PlaybackScopeDialog` keeps one draft set per filter kind while it is open.
A mode switch changes only the selected kind and the expansion flag; it never clears a set, so returning to a kind restores its checks exactly as they were left.
Nothing commits on a mode switch.
On open the dialog scrolls to the current scope when it is not already in view.

## The player's layout

`MusicPlayer`.

Screen rotation is a decision, taken in the manifest alone: every activity declares `screenOrientation="unspecified"` — the platform value for auto-rotation — and `orientation` is in the shared configChanges set, so rotating neither destroys the activity nor dismisses an open dialog.
The activities that own size-dependent layout re-apply it from `onConfigurationChanged`, keyed off the new window height, and every dialog window is `MATCH_PARENT`, so it re-measures with the window.

Shared adaptive dimensions live in `values/dimens.xml`; smallest-width resource folders provide tuned values for 320dp, 360dp, 400dp, 600dp, and 840dp windows.
The same shared dimensions are applied to Music Player, Playlist, Folder Manager, Equalizer, Metadata Editor, and reusable song, folder, and playback-scope rows.
The Metadata Editor lyrics field uses arrow-key movement for left, right, up, and down caret navigation while retaining multiline text editing.
Scope, Sort, and Language buttons are 28dp high, 68dp minimum width, 12dp horizontal padding, 8dp start/end margins.

`LayoutHelper` owns reusable view geometry and density conversion shared by Activities and Dialogs. It applies the established Activity action-button layout and compact Scope, Sort, and Language layouts. It also owns the common layout contract used by all five dialogs: shared dialog dimensions and padding, root orientation, action and section bars, header-button geometry and padding, weighted title and label widths, count and indicator spacing, weighted scrolling content, selectable-row geometry, dividers, and trailing spacers. Each dialog retains its content, theme drawables, colors, selection behaviour, window configuration, and intentional differences — including the Credits dialog's 4dp trailing gap and the resource-responsive Playback Scope rows. The helper does not own window insets or screen-specific layout decisions. `MusicPlayer`, the supporting Activities, and all five Dialogs delegate their shared layout operations and density conversion to it.

`ScreenOrientationHelper` resolves the measured Activity window configuration when the content root has usable bounds, falling back to the framework configuration before measurement. It also centralizes physical-display landscape detection, three-button navigation detection and its OEM inset fallback, the API-safe multi-window query, configuration landscape checks, and the shared minimum-height comparison. `MusicPlayer` uses these shared queries for album-art adaptation, timer visibility, and window restoration; `EqualizerActivity` uses the common height decision for its split layout. Each Activity retains ownership of its own view hierarchy and resulting layout.

Layout is recalculated from measured window bounds on divider resizing, split-screen exit, configuration changes, Activity resume, and window-focus restoration.
Carousel slot dimensions follow the artwork container's measured bounds.

Lifting the lock exposed one overlap: in a short landscape window the player's album art is gone, the weight-1 song-info group collapses to zero height, and its children spill over the seek bar, because the root does not clip children.
`MusicPlayer.applySongInfoLayout` therefore docks the group beside the transport row when the art is hidden, the orientation is landscape, and the window is at least 600dp wide (`DOCK_MIN_WIDTH_DP`): the two views are re-parented into a horizontal row — group first, then the transport row — sharing the row with 0.5 weight each.
The docked row hugs its content and carries a 48dp bottom margin: the toast lane, reserved between the side-by-side row and the bottom buttons.
Rotating back restores both views to their own rows, with their original indices and layout params.

A short, narrow window falls back to the stacked portrait layout instead, group on its own row and transport on its own row, each at full width.
In a short, undocked window the group and the seek-bar section share the space between the top bar and the transport row equally, each 0dp height with weight 1 and a 12dp gap between them.
In a full-size window the group takes the leftover space with weight 1 and the seek-bar section hugs its content below it.

In full landscape: top bar, dynamic gap, seekbar / timer, dynamic gap, fixed 56dp-high side-by-side song-information / transport group, fixed 16dp bottom margin, toast lane.
Transport controls are grouped and centered, 8dp gap at 320dp, 16dp gap from 360dp upward.
Music Player toasts are anchored to the measured 32dp toast lane and centered within its bounds.
Landscape detection uses physical display rotation. Three-button navigation uses the Android secure navigation-mode setting, with stable-system-inset fallback.

The timer row (`mTimeRow`, holding the current time and the total duration) shows only when the seek-bar section can show it in full.
In a full-size window it always shows.
In a short window where the section is given a fixed share, `updateTimeVisibility` compares the section height with what the row needs: the SeekBar height, the row's 8dp top margin, the row's height, and the section's top and bottom padding.
When the section is shorter, the row is hidden (`GONE`) and the SeekBar stays, centred in its share.
Timer visibility is independent of the seekbar, and forced `GONE` in landscape multi-window mode.
There is no orientation rule and no hard-coded height threshold: the decision is a measurement of what fits.
A half-cut timer never shows.

Swipe-triggered returns are standardized at `500ms` with the shared gentle ease-in / ease-out carousel curve.
Commit and reveal easing use the same gentler curve.
Next / Previous use the same full-slot carousel commit as a completed touch swipe.
Carousel commits retain normalized progress and follow the updated slot width when adaptive artwork sizing changes the viewport mid-transition.
Newer playback targets received during an active commit no longer cancel the slide mid-flight. The active generation completes, then the latest queued generation begins from rest.
Same-track repeat-one confirmations no longer cancel and restart an active swipe return.

## The fingers

`PlaylistAdapter`, `FolderAdapter`.

The fingers touch the rows.
Each adapter renders one list.
Neither holds the data; the activity owns it, and the adapter asks for what it needs on each bind.
`PlaylistAdapter`'s subtitle joins artist, album, and genre with a bullet, and each field is checked against the corresponding `CharacterMapper` predicate before it is rendered.
The adapter's trailing heart icon flips the row's `Song` favorite flag, forwards the change to a `FavoriteListener`, and — when the adapter's context is an `Activity` — shows the favorite confirmation toast on the same turn.

### The edge fast-scroll

`EdgeScrollHelper`.

A vertical drag that starts inside the list's leftmost or rightmost 32dp scrolls the list proportionally: a full viewport-height of finger travel maps to five percent of the total scrollable range, anchored at the position the drag began.
The gesture engages only when the content is at least three times taller than the viewport; a tap is never consumed.
`PlaylistActivity` and `PlaybackScopeDialog` both call it, so the edge width, engagement threshold, and scroll rate are the same on both surfaces by construction.

## The immune system

`PermissionChecker`.

The immune system decides what the app is allowed to touch.
The set of runtime permissions the app requests is version-gated — the media-read permission is `READ_MEDIA_AUDIO` on API 33 and later and `READ_EXTERNAL_STORAGE` below that, `POST_NOTIFICATIONS` is required from API 33, the foreground-service media-playback permission is required from API 34, and the Bluetooth connect permission is required from API 31.
Four readers use it: the player's initialization flow, the player's resume check, the transport controls' enabled state, and the folder manager's mutation gate.

## The skeleton

`FontAwesome`, `LanguageManager`.

The skeleton is the structure that everything else is built on.
`FontAwesome` is the alphabet of shapes — the icons the app writes with.
`LanguageManager` is the alphabet of words — the grammar every screen speaks in.

Every user-visible string the app shows is a resource, and the set of supported languages is declared three times:

- `LanguageManager.LANGUAGE_TAGS` — the app's own list
- `res/xml/locales_config.xml` — the platform's per-app language picker
- `app/build.gradle`'s `resourceConfigurations` — the release artifact's bound set

Three lists, one set.

## The eyelid

`OverlayManager`.

The eyelid dims the view while work is happening.
It is process-wide and reason-keyed: four reasons are in use — a cold-start library load, a metadata read, the folder-update cycle, a playlist sort — and each caller holds its own.
The overlay is attached if and only if the reason set is non-empty; `onActivityDestroyed` never touches the reason set.

---

## Why the heart is large

`MusicPlayer` is several thousand lines.
`MusicService` is over a thousand lines more.
This is a consequence of a decision, not an accident.

A large class is a problem when it fails one of four tests:

**One — it has no single sentence.**
If you cannot say what the class is for in one sentence, the class is not large; it is several.
`MusicService` has a sentence.
It is the playback state machine.

**Two — it has more than one writer.**
Every resource in this app has exactly one owner.
If `MusicService` were split, the playback state machine would acquire a second writer the moment two of the new classes both needed to touch `mState`.

**Three — it cannot be held in one head.**
This is the only honest objection to a monolith, and it is subjective.
The person who holds `MusicService` in his head built it one organ at a time, over months.

**Four — the boundaries are obvious and the coupling is not.**
If the seams are clear, extracting them is cheap.
If the seams are not clear, extracting them *creates* the loss.
In `MusicService` the coupling is the function.

`MusicService` fails none of these four.
It is large because it is one thing.

`MusicPlayer` — the brain — is a different case.
It is the surface that owns the screen, which means it holds whatever the screen needs.
That is what the brain does.
The question is not whether it is large; it is whether its arrangement is the arrangement its function required.
On that question the answer is not yet obvious.

---

## Cross-cutting concerns

Some rules cut across every system.

### Threading

Three rules:

1. State mutations run on the main thread.
2. Raw `MediaPlayer` calls run on a dedicated `HandlerThread`.
3. Bitmap decoding and playlist reorders run on dedicated single-thread executors.

Only marshalled `Runnable`s cross between the main thread and the player thread.
Only the results of executor work — never the intermediate state — are posted back to the main thread.

Every in-process event posted by `BroadcastTranslator` uses the default `ThreadMode.POSTING`, so a subscriber runs on the same main-thread turn the broadcast it consumes was originally dispatched on.

### The commit turn

Every transition the user can cause is published by the service as one service epoch, generation, and revision.
MusicPlayer applies transport, favorite, seek-range, and timing state immediately from that publication. Title and artist commit on the carousel's settle frame so they identify the artwork at rest; AlbumArtCarousel adopts the matching window, while notification and media-session state are committed by the service on the publication turn.

A resume is a publication turn too. The activity first pulls the same immutable service snapshot, then requests a fresh revision so later changes arrive through the normal observer path.
The state machine enters PLAYING before the async `player.start()` is dispatched to the player thread, so every surface flips on the same main-thread turn the user's tap arrives.
`broadcastUpdate` is the only path that commits the notification.
A transport tap produces exactly one notification commit, fired by `broadcastUpdate` when the state machine has reached the new state.

A player that returns to the foreground resyncs the same way.
`UPDATE_PLAYER` is posted, not sticky, so a player that was destroyed or backgrounded while a change broadcast fired misses it entirely.
The player pulls a full snapshot on bind and on resume with `syncDisplayFromService()`, and asks the service to re-broadcast the full snapshot with `requestPlayerResync()`.

### Decisions made on the user's behalf

The app makes a handful of decisions on the user's behalf.
It makes them quietly, and once.

The volume receiver is registered when the player binds.
Its presence *is* the session.
A service started by a Bluetooth connect is a service the user did not open, and on such a service the receiver does not exist — so a hardware volume key just adjusts the volume.

The volume handler reads the current stream volume at the moment it runs, not the value the broadcast carried, because some devices deliver the volume-change broadcast late.

When another app asks to share the output, the music ducks rather than pauses.
The duck is applied to the `MediaPlayer`'s own output, not the system stream.
The volume slider does not move.

When another app takes the output away entirely, the service pauses and remembers that it paused itself for a reason that will end.
When focus returns, the music resumes.

When the user chooses a theme, every visible activity recreates on the turn the dialog dismisses.
Not on the next launch.

When the user chooses a language, every visible activity rebuilds around it on the turn the dialog dismisses.
Not on the next launch.

---

## Known gaps

**No unit tests.**
The position is that the only test that matters is actual use.
That position finds every flaw a user will encounter and none that only a maintainer will.

**Language quality is an ongoing editorial concern.**
All sixteen supported locales carry the same resource contract as the English master.
A native speaker's review remains valuable for idiom, tone, and regional terminology.

**`MusicPlayer` is not yet obviously arranged.**
Its state, receivers, gesture handling, and rendering paths are all in one file.
The seams are visible; the arrangement that would use them is not yet obvious.

**The boundaries become clearer as the system grows.**
A volume receiver has meaning only in relation to the listening session.
A broadcast has meaning only when its state belongs to the transition that produced it.
Each new capability makes those relationships more explicit, and the architecture continues to be evaluated against the way the player is actually used.

---

## A note on the authorship

Llama Music Player was built by two: me, and AI.

I could not write code, but I could *think*.
I could reason.
I could imagine what the app should do, look like, and feel like, and describe it in words.

AI is a collective name.
It stands for the partners who carried the coding at different times: Meta AI, then Deepseek AI, then ChatGPT.

The developer made every design decision.
AI wrote the code.
Neither could have made the app alone.

The body the app is shaped as is not a metaphor the developer reached for.
It is the same principle he was trained in as a Physician Assistant: every structure in a living thing is a design that survived because the function it served was necessary.
He applied the principle to software because it is the principle he already had.

The full story is in [ORIGIN_STORY](ORIGIN_STORY.md).

---

*This document describes the codebase as it is.
The implementation is the authority for runtime behaviour; this document explains the structure and the decisions behind it.*

See [README](README.md) for installation and usage, [RELEASE](RELEASE.md) for the current release summary, and [CHANGELOG](CHANGELOG.md) for release history.
