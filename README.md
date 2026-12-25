# ChicMaths Scientific Calculator

A free, offline scientific calculator for students and teachers: natural display,
COMP, CMPLX, STAT, BASE-N, EQN, MATRIX, VECTOR and TABLE modes, calculus,
probability distributions and built-in graphing.

ChicMaths is not affiliated with any calculator manufacturer.

Copyright (C) 2026 ChicMaths. Licensed under the GNU General Public License,
version 3 or (at your option) any later version.

## What is in this repository

| Folder | What it is |
| --- | --- |
| `web/` | The calculator itself: one HTML file plus icons. The same files run as the website (PWA) and inside the Android app. |
| `app/` | The Android app: a small WebView shell that opens `web/index.html` from inside the APK. |
| `fastlane/` | Store text, changelogs and images used by F-Droid. |

## Privacy

The Android app has **no internet permission** and blocks every network load.
It collects no data, shows no ads and contains no trackers or Google libraries.
Settings are kept only on the device.

## Build the Android app

Requirements: JDK 17 or newer and the Android SDK (platform 35).

```sh
./gradlew assembleRelease
```

The unsigned APK is written to `app/build/outputs/apk/release/`.

## Release checklist

1. Edit `web/index.html` (and bump the cache name in `web/sw.js` for the website).
2. Raise `versionCode` and `versionName` in `app/build.gradle`.
3. Add `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`.
4. Commit, then tag the commit `v<versionName>` (for example `v1.2`).
   F-Droid picks up new tags automatically.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE). The ChicMaths name and logo are part of this project.
