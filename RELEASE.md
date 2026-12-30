# Llama Music Player v2.3.9

**Release date:** December 30, 2026

## Overview

Version 2.3.9 aligns dialog status-bar presentation with the application background and prevents repeated Metadata Editor MODIFY requests while permission resolution or file selection is in progress.

## Fixed

- **Dialog status-bar colour:** Updates the shared dialog window helper so dialog status-bar areas use the same application background colour as the activities. Activity window configuration remains unchanged.

## Improved

- **Metadata Editor MODIFY interaction:** Disables MODIFY immediately after the existing single-instance guard is acquired. The action button is restored when edit mode is entered or when permission resolution and file-picker attempts return without entering edit mode, preventing repeated requests without leaving the control disabled.

## Preserved

- Existing dialog inset handling, activity system-bar behaviour, background permission resolution, URI reuse, SAF fallback, and metadata update flow are retained.
