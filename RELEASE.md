# Llama Music Player v2.2.3

**Release date:** December 21, 2026

## Overview

Version 2.2.3 keeps playback information current while adaptive layouts hide the album-art carousel and resumes pending artwork transitions when the viewport returns.

## Changes

- **Adaptive artwork presentation:** Preserves pending artwork reveals while the carousel is hidden and resumes them when a measurable viewport returns.
- **Playback information:** Updates title, artist, and seek state from the latest service snapshot while artwork is hidden.
- **Artwork resolution:** Distinguishes a confirmed no-art result from read/decode failures, and re-decodes artwork after cache eviction instead of treating a cache miss as proof that artwork is absent.

## Compatibility

The no-timeout artwork invariant, playback authority, playlist, folder-management, localization, and existing adaptive layout behavior remain unchanged.
