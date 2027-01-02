# Privacy Policy for Llama Music Player

**Last Updated:** January 01, 2027

## Overview

This document describes how Llama Music Player handles application data and device permissions.

## No Data Collection

Llama Music Player does **not** collect, transmit, or store any personal information.

Llama does not request your name, email address, or any other personally identifiable information.
It does not monitor your location, gather device identifiers, access your contacts, messages, or call history, or integrate with any advertising or analytics network.

## On-Device Storage and Backup

Llama Music Player does not operate an account service or send your library information to its developer or to an app-operated remote service.
The application stores its working data on your device.

Android system backup is enabled in the application manifest.
If backup is enabled in your device or account settings, Android may include application data in the backup destination configured for your device.
That transfer is managed by Android's backup service, not by Llama Music Player, and follows the backup settings you choose.

The app stores the following information locally:

- **Song metadata and favorites** (title, artist, album, genre, and favorite state) - stored in the local SQLite database
- **Album artwork** - cached in memory for efficient display; embedded artwork edits are written to the selected audio file
- **Equalizer preferences** - stored in SharedPreferences
- **Playback state** (current track, position, repeat and shuffle settings) - stored in SharedPreferences
- **Playback scope** - the selected mode and filter values are stored in SharedPreferences
- **Selected music folders** - their app-level registrations are stored in SharedPreferences; Android-managed SAF grants provide the corresponding document access
- **Theme and language preferences** - stored in SharedPreferences

The seventeen languages the app ships are resource folders bundled in the APK.
No translation service, API key, or network call is involved.
Selecting a language changes the display strings on your device; it does not tell anyone anything about you.

The app's own components communicate through typed in-process events delivered by greenrobot EventBus and package-scoped Android broadcasts protected by the app's signature-level permission.
These mechanisms carry internal application events such as playback updates and UI requests.
They are not analytics or telemetry channels, and the app does not send event data to a remote service.

## Permissions

Llama Music Player declares only the permissions used by its music library, playback, and audio features.
Android presents runtime permission requests when the related feature needs access:

- **Music library access** - `READ_MEDIA_AUDIO` on Android 13 and later, or `READ_EXTERNAL_STORAGE` on earlier supported versions.
- **Notifications** - `POST_NOTIFICATIONS` on Android 13 and later, so playback and library notifications can appear in the shade.
- **Bluetooth** - `BLUETOOTH_CONNECT` on Android 12 and later for headset connection state and media-button routing.
- **Album artwork** - `READ_MEDIA_IMAGES` on Android 13 and later, or `READ_EXTERNAL_STORAGE` on earlier supported versions, is requested by the Metadata Editor when the user selects artwork, not as part of the initial library permission flow.
- **Audio and playback** - `MODIFY_AUDIO_SETTINGS` and `WAKE_LOCK` support audio effects and sustained playback.
  `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` are declared in the manifest; Android grants the media-playback service-type permission at install time rather than presenting it as a runtime prompt.
- **Battery optimization** - when the user chooses uninterrupted playback support, the app opens Android's system settings for the battery-optimization exemption.
  The choice is managed by Android.

Storage Access Framework grants are requested through Android's system document picker when a feature needs access to a selected folder or document. The app-owned Storage Browser provides navigation and selection only; it does not bypass Android's grant flow. Persisted grants are retained on-device so the app can reuse access the user previously approved.

Each permission is used for the feature described above.
The app does not use these grants to collect or transmit personal information.

## Third-Party Services

Llama Music Player integrates **no third-party analytics, advertising, or tracking services**.

The app uses three open-source libraries:

- **jaudiotagger** - for reading and writing ID3 metadata tags
- **FontAwesome** - for vector icon rendering
- **greenrobot EventBus** - for delivering in-process events between the app's own components

All three libraries operate entirely on your device and do not transmit any data.
greenrobot EventBus dispatches events in memory, inside the app's own process; it has no network capability and is not configured to use one.

## Security

The app has no account system, analytics endpoint, or advertising network.
Its database and preferences are stored in application storage.
Android's optional system backup may copy app data according to the device's backup settings; the app does not control that service.
Your selected folders, music files, and playback preferences remain on the device and are accessed through Android's storage permissions. The app-owned Storage Browser does not bypass those permissions: Android issues any new SAF grant, and Llama stores only the grant Android returns.

The app's internal event mechanisms are used for local component communication, not remote reporting. The application does not operate an event-collection endpoint or transmit these internal events to the developer.

## Children's Privacy

Llama Music Player does not collect any personal information from any user, including children under the age of 13.
The app contains no social features, user accounts, or mechanisms for data collection.

## Policy Updates

This privacy policy may be revised from time to time.
Any updates are reflected by the "Last Updated" date at the top of this document.

## Contact

If you have any questions about this privacy policy, please reach out to the developer:

**Richard Korbla Adzido**
oneadzido@gmail.com

**Llama Music Player respects your privacy.**
