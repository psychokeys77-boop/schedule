# ClassFlow – Android App

This is a ready-to-build **Android Studio project** that wraps your ClassFlow
HTML app in a native WebView, so it installs and runs like a normal Android app.

Your original `code_artifact__123_.html` file was copied unchanged into
`app/src/main/assets/index.html` — nothing about the app itself was rewritten,
it's just packaged for Android.

## What's included
- A native `MainActivity` that loads `index.html` in a full-screen WebView
- `localStorage` support enabled (the app's save/load of schedules relies on it)
- Image-upload buttons wired to Android's native file/photo picker
- The system back button navigates within the app instead of closing it
- Internet permission (needed once, to load the Tailwind CSS CDN script and the logo image)

## How to build the APK

### Option A — Android Studio (easiest)
1. Download/unzip this project folder.
2. Open **Android Studio** → `File > Open` → select the `ClassFlowApp` folder.
3. Let Gradle sync (it will download the Android build tools automatically).
4. Click `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
5. The APK will appear in `app/build/outputs/apk/debug/app-debug.apk`.
6. To run it, either click the ▶ Run button with a phone/emulator connected,
   or copy the APK to your phone and tap it to install (enable "install unknown apps" for the file manager you use).

### Option B — Command line (if you already have the Android SDK installed)
```
cd ClassFlowApp
./gradlew assembleDebug
```
The APK will be in `app/build/outputs/apk/debug/app-debug.apk`.

## Notes / limitations
- The app currently loads Tailwind CSS from a CDN and the logo from a remote URL,
  so the device needs internet the first time it opens (results get cached after that).
  If you want it to work fully offline, tell me and I can bundle Tailwind locally
  and inline/download the logo into the project.
- Text-to-speech (the 🔊 buttons) uses the browser's Web Speech API, which works
  on most Android WebViews but voice quality/availability depends on the device.
- To publish this on the Google Play Store you'd need a signed release build and
  a Play Console developer account — happy to walk through that if you want to go there.
