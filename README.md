# Desi Music AI

An Android WebView companion for the official ACE-Step v1.5 music-generation Space.

## Important architecture note

This first APK is a **remote-service client**, not a copy of the multi-gigabyte model weights. ACE-Step runs on the Hugging Face Space; the Android app provides a branded mobile shell and opens the official interface. Generation availability, speed, queues, login requirements and free GPU quotas are controlled by the Space provider and may change.

The ACE-Step v1.5 Space declares the MIT license. Keep upstream attribution and license notices when redistributing any upstream code. This app does not bundle model weights.

## Device compatibility

The app shell can run on Android devices, including Samsung Galaxy S24 FE. It does not attempt to run ACE-Step inference locally. The local on-device ACE-Step route is not assumed to work on the S24 FE's Exynos hardware.

## Build APK from a phone

GitHub Actions builds the debug APK:
1. Open the **Actions** tab in this repository.
2. Run **Build Android APK** (or push a commit to main).
3. Open the completed workflow run.
4. Download the `desi-music-ai-debug-apk` artifact and install the APK on Android.

## Upstream

- ACE-Step v1.5 Space: https://huggingface.co/spaces/ACE-Music/Ace-Step-v1.5
- ACE-Step project: https://github.com/ACE-Music/ACE-Step-1.5
- ACE-Step C++ implementation (future self-hosted backend option): https://github.com/ServeurpersoCom/acestep.cpp

## Current limitations

- Requires internet access.
- Uses the official hosted Space; it is not a private or guaranteed-free inference server.
- Generated audio download behavior depends on the hosted interface and Android WebView support.
- This starter does not yet provide a self-hosted inference server or an offline model.


Build workflow: `.github/workflows/build-apk.yml` runs on pushes to `main` and can also be started manually from the Actions tab.
