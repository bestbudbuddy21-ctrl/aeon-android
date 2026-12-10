# Aeon Android

This repository tracks the Aeon Android v0.10.3 reviewed source bundle and its automated Android build.

## Get the source

Download `AeonAndroid_v0.10.3_reviewed_source.zip` from the repository and extract it. The project root is the `AeonAndroid/` directory inside the archive.

The bundle contains the complete Android Studio/Gradle project, Python cognitive engine, tests, architecture notes, and third-party notices. It excludes Python bytecode and local build/test caches.

## Build and test

Requirements: JDK 17, Android SDK platform 36, Android build tools 36.0.0, Gradle 8.13, and Python 3.13.

From the extracted `AeonAndroid/` directory:

```bash
python -m pip install --upgrade pytest
python -m pytest -q
gradle --no-daemon :app:assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions runs the same Python regression tests and then builds the APK. The resulting APK is uploaded as the `aeon-debug-apk` workflow artifact.

## Current verification boundary

The reviewed source bundle passed 10 host-side Python regression tests. An Android APK build, device launch, and live Hugging Face inference are not yet verified. Those require the Android build environment and a valid Hugging Face token/model accessible to the user's account.

The application uses Android Keystore for token encryption. Never commit a personal Hugging Face token or an APK configured with a personal token.
