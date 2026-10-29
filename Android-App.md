# Android App

The Android app bundles the whole web app inside the APK, so it works offline and opens instantly. It adds a few native helpers: camera access for barcode scanning, the share sheet, saving backups to Downloads, and label search.

## Install
1. On the phone, download **[ShelfAndStock.apk](https://github.com/real-CAK3D/ShelfandStock/releases/latest/download/ShelfAndStock.apk)** (always the newest version; all versions are on the [Releases page](https://github.com/real-CAK3D/ShelfandStock/releases)). The web app has the same link under **Settings › Get the Android app**.
2. Open the file and allow installing from your browser when Android asks. It installs over an earlier version and keeps your kitchen.

## Build
Requires the Android SDK and JDK 21:

```bash
android/build.sh
```

Output: `dist/ShelfAndStock-<version>.apk` (debug-signed).
