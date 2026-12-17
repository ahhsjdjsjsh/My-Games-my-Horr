# Hollow Manor — Android APK Build Guide (SL Developers)

This repository includes a self-contained Android Studio / Gradle project in `android/` (complete with `gradlew`, `gradlew.bat`, and `gradle/wrapper/`) pre-configured for **landscape orientation** (`sensorLandscape`), immersive fullscreen, hardware-accelerated WebGL/WebAudio, and package ID `com.sldevelopers.hollowmanor`.

## Prerequisites (Local / CI Machine with Android SDK)
- JDK 17+
- Android SDK (Compile & Target SDK 35, Min SDK 24)
- Node.js 20+ (only needed when rebuilding updated web assets before packing the APK)

## Step 1: Rebuild Web Assets (Optional After Code Changes)
Pre-built web assets are already bundled in `android/app/src/main/assets/`. Whenever you update TypeScript/React code, refresh the bundle before building the APK:
```bash
npm install
npm run build
```
Gradle automatically syncs `dist/` into `android/app/src/main/assets/` via the `syncWebAssets` task before compiling.

## Step 2: Build the Android APK
Using the included Gradle Wrapper (or open `android/` in Android Studio and select **Build > Build Bundle(s) / APK(s) > Build APK(s)**):
```bash
cd android
chmod +x gradlew
./gradlew assembleDebug
```
The debug APK will be generated at:
`android/app/build/outputs/apk/debug/app-debug.apk`

For a Release APK:
```bash
./gradlew assembleRelease
```

## Optional: Point APK to a Live Multiplayer Server
Multiplayer uses the Node.js + WebSocket backend (`server.ts`). To launch the APK directly against your deployed HTTPS server URL, set `server_url` in `android/app/src/main/res/values/strings.xml` before building.

## Firebase Auth Note for Native Android
Download `google-services.json` from your Firebase Console (`idyllic-antler-33x0l`) for package `com.sldevelopers.hollowmanor` and place it at `android/app/google-services.json` if adding native Firebase SDK plugins.
