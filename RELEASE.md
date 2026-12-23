# Llama Music Player v2.2.8

**Release date:** December 23, 2026

## Overview

Version 2.2.8 prevents provisional album artwork from appearing during a scope handoff. When the current song is retained temporarily outside the new scope, the carousel waits for the service to resolve and publish the actual replacement target before transitioning.

## Changes

- **Scope-handoff carousel:** Hides scoped neighbours while the displayed Grace Period song is no longer a member of the active scope. The first song in the new scope can no longer leak into the carousel before the real handoff destination is known.
- **Committed target transition:** Once the service publishes the resolved replacement target, the carousel performs its normal transition directly to that song's artwork.

## Compatibility

Playback selection and handoff remain service-owned. MediaPlayer completion, the service-owned full, scoped, and current playlist projections, repeat and shuffle behavior, Grace Period handling, and empty-scope recovery remain intact. No user data or library metadata format changes are introduced.
