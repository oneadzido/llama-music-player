# Llama Music Player v2.0.8

**Release date:** December 16, 2026

## Overview

Version 2.0.8 aligns the Home return confirmation window with the 2-second message shown to the user, keeping the second-tap gesture available for the full duration of its instruction.

## Fixed

- **Home return confirmation timing:** Extends the second-tap confirmation window from 1000 ms to 2000 ms to match `ToastManager.LENGTH_NORMAL` and the visible “Tap again to return home” message.

## Preserved

- The Home button's existing two-tap confirmation flow, visual states, cancellation behavior, and confirmed return delay.
- Existing toast presentation and localization.
