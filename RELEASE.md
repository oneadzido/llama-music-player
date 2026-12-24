# Llama Music Player v2.2.9

**Release date:** December 24, 2026

## Overview

Version 2.2.9 restores end truncation for long Playlist search hints and centralizes shared interface colours in Android resources while preserving the established appearance.

## Changes

- **Playlist search hint truncation:** Keeps the search input single-line and explicitly truncates overflowing hint text at the end.
- **R8 keep-rule coverage:** Adds explicit documentation and keep entries for the search helper and newer application classes while preserving the existing broad application-package keep rule.
- **Shared colour resources:** Moves repeated interface colours and the selectable theme palette into Android resources, then resolves programmatic view colours through the existing ThemeHelper API without changing their values or palette order.

## Compatibility

The search query limit, filtering behavior, theme-derived hint colour, toolbar replacement, keyboard handling, playback state, playlist ownership, and existing interface colour values remain unchanged. No user data or library metadata format changes are introduced.
