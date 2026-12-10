# Aeon Android

Aeon Android v0.10.3 is an Android application wrapper around the existing Aeon Python cognitive engine. The reviewed source bundle is currently delivered in the project conversation as `AeonAndroid_v0.10.3_reviewed_source.zip`.

**Repository state:** this GitHub repository is currently only a landing-page bootstrap. The reviewed source tree and the GitHub Actions build workflow have not yet been committed here. Do not assume that a clone of this repository is currently buildable.

## Reviewed source bundle

The archive includes the Android Studio/Gradle project, Python engine, tests, architecture documentation, third-party notices, and review notes. It excludes Python bytecode and local test caches.

## Verification status

- Host-side Python regression suite: 12 tests passed.
- Python source compilation: passed.
- Android APK build: not yet run; this development environment did not have Gradle or the Android SDK.
- Physical-device install / launch: not yet run.
- Live Hugging Face chat and embedding calls: not yet run; no user token was supplied.

## Intended build requirements

JDK 17, Android SDK platform 36, build tools 36.0.0, Gradle 8.13, and Python 3.13.

From the extracted `AeonAndroid/` project directory:

```bash
python -m pip install --upgrade pytest
python -m pytest -q
gradle --no-daemon :app:assembleDebug
```

The debug APK should be produced at `app/build/outputs/apk/debug/app-debug.apk`.

## Security

The Android app is designed to keep the Hugging Face token encrypted with Android Keystore. Never commit a personal token or an APK configured with a personal token.
