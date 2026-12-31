# YourTube Android shell (v99)

This project wraps the live YourTube site in Android's built-in System WebView. It does **not** use TWA, Chrome, or Google Play Services.

## Remote updates
The app opens `https://yourtube.tomarnol.workers.dev/` on every launch. Web UI, CSS, and JavaScript updates deployed to that same URL become available without reinstalling the APK. Changes to this Android project (native code, app icon, permissions, package identity) still require a new APK.

## Fire HD 8 (2018) compatibility
- `minSdk 23`; Fire OS 6 / Android 7.1 (API 25) is within the declared range.
- No Google Play Services dependency.
- Uses Android's installed System WebView provider. It does not install Chrome or Google Play Services.
- The device must have a working, sufficiently recent WebView provider. If Amazon's WebView is too old or disabled, the app may not render correctly.
- `armeabi-v7a` is supported by Android's Java app runtime; no native ABI-specific library is included.

## Build
Use Android Studio with JDK 17 and Android SDK Platform 35:
1. Open this folder in Android Studio.
2. Let Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).
4. For a release APK, configure signing and choose Build > Generate Signed Bundle / APK.

CLI (with Android SDK configured):
```bash
./gradlew assembleDebug
```
The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitations
- This is a remote-first wrapper. The offline page is bundled, but the YourTube app itself requires network access; the complete site is not bundled for offline use.
- This initial shell has not been compiled or tested on a physical Fire HD 8 (2018). Validate playback, fullscreen video, file selection/downloads, Picture-in-Picture, keyboard, and WebView behavior on the actual tablet before distributing.
- The supplied site URL could not be reached from the build environment during preparation, so live-site response and headers were not verified here.
- Do not use this remote-loading design to load untrusted third-party content. Keep the HTTPS origin under your control.
