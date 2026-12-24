# Audio Bridge

English · [한국어](README.ko.md)

Audio Bridge switches your Bluetooth earbuds between a Mac and a Galaxy phone when you start playing audio on either device. Galaxy calls take priority. When the earbuds move from the Mac to the phone, Audio Bridge can pause Mac playback.

## Downloads

| Download | Requirements |
| --- | --- |
| [macOS DMG · v0.1.0-beta.3](https://github.com/jangMMSoo/audio-bridge/releases/download/v0.1.0-beta.3/AudioBridge-0.1.0-beta.3-macOS-universal.dmg) | macOS 14.2 or later, Apple Silicon or Intel |
| [Galaxy companion APK · v0.1.0-beta.1](https://github.com/jangMMSoo/audio-bridge/releases/download/v0.1.0-beta.1/AudioBridge-0.1.0-beta.1-android.apk) | Android 17 or later |
| [Mac release notes and SHA-256](https://github.com/jangMMSoo/audio-bridge/releases/tag/v0.1.0-beta.3) | ZIP alternative and checksums |

[Support development on Buy Me a Coffee](https://buymeacoffee.com/ntaro117)

The Mac beta is ad hoc signed and has no Apple notarization. If macOS blocks the first launch, verify the download and checksum, then use **System Settings → Privacy & Security → Open Anyway** for Audio Bridge. [Apple’s instructions](https://support.apple.com/en-us/102445)

## Getting started

1. Pair the same earbuds with both devices and connect the devices to the same Wi-Fi network.
2. Open the DMG, drag **Audio Bridge.app** to **Applications**, and launch it. Look for the earbud icon in the Mac menu bar. Install the companion APK on your Galaxy.
3. Select the same earbuds in both apps. Complete the Galaxy companion device approval and grant the requested Bluetooth, playback detection, phone and local network permissions. On the Mac, allow Bluetooth, system audio and local network access.
4. In the Mac menu, choose **휴대폰 연결 코드 복사** (Copy phone pairing code). Paste the code into the Galaxy app under **설정 → 연결 코드 붙여넣기** (Settings → Paste pairing code). Keep this code private.
5. Verify manual switching in both directions first, then turn on automatic switching in both apps. It starts off by default.

The [Korean user guide](USER_GUIDE.ko.md) has detailed setup and troubleshooting steps. The app interface currently uses Korean.

## Beta status and privacy

Bidirectional audio and call priority were tested on an Apple Silicon Mac with Galaxy Buds4 Pro and a Galaxy phone running Android 17 / One UI 9.0. The universal package includes an Intel build. Intel runtime, other earbuds, and extended sleep and restart scenarios still need testing.

The Mac checks audio levels to detect playback, and the phone checks media session state. The apps communicate directly over the local network and do not save or upload audio recordings. See the [privacy notice](PRIVACY.md).

Report issues with your OS, app version, earbud model, and steps to reproduce. Leave pairing codes, keys and other private information out of the report. [GitHub Issues](https://github.com/jangMMSoo/audio-bridge/issues)
