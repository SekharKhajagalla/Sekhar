# JARVIS Edge — Motorola Edge 60 Pro Android Project

Target Device: **Motorola Edge 60 Pro** (Android 15 / API 35, Dimensity 8350 Extreme `arm64-v8a`)
Package ID: `com.jarvis.motoedge60pro`
Version: `1.0.0` (code `1`)

## Option 1: Build APK in the Cloud (Zero Local Setup via GitHub Actions)
1. Unzip this folder and push it to a GitHub repository.
2. Open the **Actions** tab on GitHub and run **Build Moto Edge 60 Pro APK**.
3. Download `jarvis-moto-edge-60-pro-debug-apk`, extract `app-debug.apk`, transfer it to your Moto Edge 60 Pro, and install.

## Option 2: Build APK Locally with Android Studio or CLI
1. Open this folder in **Android Studio Ladybug / Meerkat** (or newer).
2. Let Gradle sync (Android SDK 35 + JDK 17).
3. Connect your Moto Edge 60 Pro via USB Debugging or select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Output APK path: `app/build/outputs/apk/debug/app-debug.apk`.

## Sideloading onto Motorola Edge 60 Pro (Android 15 Hello UI)
1. Transfer the `.apk` file to your phone's **Downloads** folder.
2. Tap the `.apk` in **Files** and allow **Install unknown apps** for Files/Chrome.
3. On first launch, tap **Allow** when prompted for **Microphone** access so "hey jarvis" and the native `SpeechRecognizer` work hands-free.
