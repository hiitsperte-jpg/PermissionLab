# PermissionLab

An educational Android app that shows how the runtime permission system behaves:
a grid with one button per runtime-requestable permission. Tap to make the
system show its dialog, watch grants turn buttons green, and see what happens
when you deny.

- 40 runtime-requestable permissions (Camera, Mic, Location, Contacts, SMS,
  Phone, Media, Bluetooth, Nearby devices, Notifications, ...)
- Two "special" permissions (All files access, Exact alarms) that open their
  exact Settings pages instead, because dialogs cannot grant them
- Status line: granted X of 40, updates live
- Long-press any button to open App info, where you can reset grants
- About + How it works in the three-dot menu
- Material 3, dynamic colours, light and dark themes
- Only ever ASKS for permissions; never uses them. No internet permission,
  no accounts, no ads, no tracking

## Build

```bash
./gradlew assembleDebug
```

APK lands at `app/build/outputs/apk/debug/app-debug.apk`.
Min Android 7.0 (API 24), target Android 14 (API 34).

## Notes

- Permissions needing a newer Android are shown greyed with their API level.
- Background location asks for fine location first, as Android requires.
- Legacy permissions (outgoing calls, external storage) are capped in the
  manifest with maxSdkVersion, so modern devices simply deny them silently.
- Deny twice and Android stops showing dialogs: reset in App info.

## Releases

Push a commit to `main` whose message contains `[release]` and CI builds the debug APK, packages a source zip and publishes both to a GitHub release.

MIT License, (c) 2026 Matthew.
