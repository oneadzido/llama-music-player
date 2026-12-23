# Llama Music Player v2.2.6

**Release date:** December 23, 2026

## Overview

Version 2.2.6 restores the theme-derived muted colour for the Playlist search hint, matching the placeholder treatment used by the Metadata Editor.

## Changes

- **Search hint colour:** Uses `ThemeHelper.getMutedThemeColorInt()` so the hint follows the active theme at the same reduced intensity used by Metadata Editor hint fields.
- **Theme updates:** The existing search theme-application pathway reapplies the muted hint colour when the application theme changes.

## Compatibility

The search field's text colour, clear control, toolbar replacement, keyboard behavior, search matching, and existing single-instance guard remain unchanged.
