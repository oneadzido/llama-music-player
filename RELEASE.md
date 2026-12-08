# Llama Music Player v1.8.4

**Release date:** December 08, 2026

## Overview

Version 1.8.4 standardizes toast text alignment across activities and provides an immediately available album-art placeholder for every carousel slot.

## Fixed

- Centered toast TextViews within their overlay containers using shared layout gravity and disabled font padding. The same layout applies to temporary toasts and persistent overlays across all activities.
- Preloaded the carousel's resource placeholder during attachment and reused it when themed artwork is unavailable.
- Displayed the resolved placeholder in the previous, current, and next carousel slots, as well as the reveal overlay, whenever embedded artwork is unavailable.

## Preserved

- Activity-specific toast placement, overlay lifecycle, reattachment, fading, and dismissal behavior.
- Carousel paging, shared artwork caching, real-art neighbour decoding, reveal timing, and commit handling.
