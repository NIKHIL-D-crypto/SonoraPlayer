# Sonora — Offline Android Music Player

Sonora is a native Android music player for audio files already stored on your device. It does not stream music and does not require an account, API key, or internet connection.

## Features

- Scans the device's local music library using Android MediaStore
- Browse by songs, albums, artists, and folders
- Search by song title, artist, or album
- Like songs and keep a local favourites list
- Create and delete local playlists; add or remove tracks
- Sort by title, artist, recently added, or duration
- Background playback through AndroidX Media3 `MediaSessionService`
- Lock-screen and notification media controls provided by Android's media session
- Previous, next, play/pause, seek, shuffle, and repeat off/all/one
- Pauses appropriately when audio focus is lost and handles headphone disconnects through ExoPlayer
- Dark interface with album artwork when the device provides it

All library metadata, favourites, and playlists stay on the device. The app declares no internet permission and sends no analytics.

## Build an APK using GitHub Actions (phone-friendly)

1. Create a new GitHub repository for this project.
2. Upload the **contents** of this project ZIP into the repository root. Keep the folders in place, especially `.github/workflows/build-apk.yml`.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab and select **Build Sonora APK**.
5. Open the latest successful workflow run. In **Artifacts**, download `Sonora-debug-apk`.
6. Extract the downloaded artifact ZIP. It contains `Sonora-debug.apk`.
7. Install the APK on your Android phone, then open Sonora and grant the music-access permission.

The workflow also runs automatically when you push to `main` or `master`. To attach the APK to a GitHub Release, create and push a tag whose name starts with `v`, for example `v1.0.0`.

## Build locally

The project uses Gradle 8.13, Android Gradle Plugin 8.13.2, Kotlin 2.3.0, compile SDK 36, and AndroidX Media3 1.11.1. Open the project root in Android Studio and let Gradle sync before building the `app` debug variant.

## App details

- App name: Sonora
- Application ID: `com.nikhil.sonora`
- Minimum Android version: Android 8.0 (API 26)
- Target SDK: 36
- Version: 1.0.0

## Permissions

- `READ_MEDIA_AUDIO` on Android 13 and newer, or `READ_EXTERNAL_STORAGE` on older Android versions: read local audio files.
- `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK`: keep audio playback running in the background.

No internet permission, microphone permission, contacts permission, location permission, or account sign-in is included.

## Notes

- The APK produced by the included workflow is a **debug-signed APK** intended for installation and testing. It is not a Play Store release build.
- Supported audio formats depend on Android/Media3 decoder support on the device.
- Album artwork is shown when Android's media library exposes it.
- This repository is the native Android version; it is separate from any browser-based Sonora/PWA project.
