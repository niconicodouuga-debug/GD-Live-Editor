# GD Live Editor

Real-time cooperative Geometry Dash editor mod, targeting Android 64-bit / Geometry Dash 2.206 with Geode v3.0.0.

The complete source project is stored as `GD-Live-Editor.tar.gz`. The GitHub Actions workflow extracts it, builds the Android64 Geode package, and publishes the resulting `.geode` as an artifact named `GD-Live-Editor-Android64`.

## Build
A push to `main` starts the Android build automatically. You can also run it from Actions with **Build GD Live Editor (Android64)** → **Run workflow**.

## Important
This is an experimental collaborative editor. Back up your levels before testing. The relay uses an unencrypted WebSocket connection and is intended for a private Wi-Fi/hotspot network only.
