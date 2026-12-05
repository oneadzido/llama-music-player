# Llama Music Player v1.8.1

**Release date:** December 05, 2026

## Overview

Version 1.8.1 tightens layout, carousel motion, and playback-state awareness.

Layouts now adapt to measured window size across portrait, full landscape, and split-screen, with shared dimensions for all Activities. Buttons stay consistent. Toasts, timer, and transport controls align to measured space instead of fixed offsets.

Carousel motion is smoother and more predictable. Swipe returns, commits, and reveals share one gentle curve. Next / Previous now animate like a real swipe. In-flight transitions are no longer cancelled by newer targets or repeat-one confirmations.

Folder Manager and Metadata Editor now read playback state directly from the MusicService Binder, so they stay correct on resume and reconnect. Audio-effect work is off the UI thread.

## Changed

- Adaptive layout for portrait, full landscape, and split-screen using measured window size and shared dimensions.
- Consistent action button and title layout across Activities and Dialogs.
- Smoother carousel motion: unified easing, `500ms` swipe returns, swipe-like Next / Previous, and no mid-flight cancellation.
- Folder Manager and Metadata Editor now use the MusicService Binder for playback-sensitive state.
- Audio-effect work moved off the UI thread.

## Fixed

- Playlist refresh during genre loading is deferred and replayed instead of dropped.
- Repeat-one no longer restarts an active swipe return.
- Toasts, timer, and transport controls align to measured space instead of fixed offsets.
