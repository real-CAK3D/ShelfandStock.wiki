# Android App

The Android app bundles the whole web app inside the APK, so it works offline and opens instantly. It adds a few native helpers: camera access for barcode scanning, the share sheet, saving backups to Downloads, and label search.

## Install
1. Copy `ShelfAndStock-<version>.apk` to the phone and open it.
2. Allow installing from that source when Android asks.

## Build
Requires the Android SDK and JDK 21:

```bash
android/build.sh
```

Output: `dist/ShelfAndStock-<version>.apk` (debug-signed).
