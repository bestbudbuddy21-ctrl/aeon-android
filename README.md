# Aeon Android — v0.10.3 preview

This repository contains the CI build configuration for the Aeon Android v0.10.3 source release.

## Add the source bundle once

The connected GitHub integration can edit repository text files, but it cannot upload a local binary archive to this repository. I prepared a clean source archive for that one upload:

**File to add:** `AeonAndroid_v0.10.3_source.zip`

Download the prepared archive from this ChatGPT conversation, then on GitHub open this repository, choose **Add file → Upload files**, upload it at the repository root, and commit the change to `main`. The archive contains the complete Android project under `AeonAndroid/`; generated Python bytecode and local test caches were excluded.

## Automated build

Once the archive is committed, **Aeon Android CI** starts automatically. It extracts the source, runs the host-side Python test and compilation check, builds a debug APK using JDK 17, Python 3.13, Android SDK platform 36, build tools 36.0.0, and Gradle 8.13, then uploads the APK as the `aeon-debug-apk` artifact.

To retrieve it, open **Actions → Aeon Android CI → latest successful run → Artifacts**.

## Local verification already completed

In the prepared source tree:
- Host-side regression test: 1 passed.
- Python source compilation: passed.

Those checks do not verify the Android APK, physical-device launch, or live Hugging Face inference. The Actions result will provide the first actual APK build check. Physical-device and live-provider checks remain separate.

## Security

No personal Hugging Face token is included in the source archive. The app is designed to encrypt the configured token using Android Keystore. Never upload a personal token, local `.env` file, or an APK configured with a personal token.
