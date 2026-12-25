# zMedia for Android

An app for a home media library. Ask for a title, follow it until it is there, move it, change its
quality, or delete it. It works on top of Radarr, Sonarr, Lidarr, Jellyfin and similar tools.

> [!IMPORTANT]
> The app does nothing without a zMedia server and its app key. The source of the app and the server
> is **not public**. This repository holds only the signed APKs. You can use the app if somebody runs
> a zMedia server for you, or has given you the source to run your own.

## What you need

- A phone with **Android 16 or newer** and a 64-bit ARM processor (`arm64-v8a`)
- The **address** and the **app key** of a zMedia server

## Install with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) also brings updates.

1. In Obtainium, choose *Add App* and paste this address:

   ```
   https://github.com/JevonThompsonx/zmedia-android-releases
   ```

2. Add the app, then install it. Allow Obtainium to install apps when Android asks.

## Install the APK yourself

1. On the phone, download the `.apk` from the
   [latest release](https://github.com/JevonThompsonx/zmedia-android-releases/releases/latest).
2. Open it, and allow your browser or file manager to install apps when Android asks.
3. For an update, install the newer APK over the old one. Your settings stay.

## Connect

Open the app and enter the address and the app key that the server's setup printed. You can paste
both lines at once. Keep the key secret: anyone who has it can change and delete the library.

If you run the server, update it before the app. Both should have the same version.

## Run your own server

This needs the source. Its `README.md` has the full guide, and a text to paste into an AI agent that
does the server setup for you.

## Install by an agent

To let an agent install the app from a computer, switch on
[USB debugging](https://developer.android.com/studio/debug/dev-options), connect the phone, and paste
this:

```text
Install the zMedia Android app on my connected phone with adb.
Releases: https://github.com/JevonThompsonx/zmedia-android-releases

1. Check that adb and apksigner are here. Ask me before you install anything on this computer.
2. Check that exactly one phone is connected. If there are more, ask me which one. It needs
   ro.build.version.sdk 36 or higher and arm64-v8a in ro.product.cpu.abilist. If not, stop.
3. Download the .apk of the latest release into a new, empty folder.
4. Run apksigner verify --print-certs on it. The SHA-256 of the certificate must be
   18e2e0e116fa317ae14ac411c2be9e06d506db08fe7ec12120218fc70fecda69. If it differs, stop and tell me.
5. Install it with adb install -r. If the signature conflicts with an installed copy, stop and ask me.
   Never uninstall the app on your own, because that removes its settings.
6. Check that com.jsquared.zmedia is installed, and tell me the version.
7. Tell me to enter the server's address and app key on the phone myself. Do not ask me for the key.
```

## Check a download

`apksigner verify --print-certs <apk>` must show this SHA-256 for the certificate:

`18e2e0e116fa317ae14ac411c2be9e06d506db08fe7ec12120218fc70fecda69`

## Third-party software

AndroidX and Jetpack Compose, Kotlin, OkHttp, Coil, LiteRT-LM and sherpa-onnx (all Apache 2.0), and the
font Big Shoulders (SIL Open Font License 1.1).
