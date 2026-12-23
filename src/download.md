---
title: "Get Kvick"
description: "Install Kvick: the signed APK for Android from GitHub Releases, with Obtainium for updates, and the Windows preview with winget, an MSI or a portable zip."
nav_order: 1
---

# Get Kvick

> [!NOTE]
> Kvick for Android is a **stable** release (0.1.0 and later) and you install it from GitHub. Google Play comes after a
> closed test, F-Droid later. Windows is a preview.

> [!IMPORTANT]
> **Android testers wanted.** Kvick is in a closed test on Google Play, and we need testers for at least 14 days.
> Email the Google account you use in Google Play, and your country, to
> [hexagon@56k.guru](mailto:hexagon@56k.guru?subject=Kvick%20tester) to be included.
> When you have been added, install Kvick from [Google Play](https://play.google.com/store/apps/details?id=guru.k56.kvick). The link only works for testers;
> everyone else can install Kvick from GitHub.

<p class="get"><a class="get-main" href="https://play.google.com/store/apps/details?id=guru.k56.kvick"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M5 2.5v19l15-9.5z"/></svg><span><b>Google Play</b><small>Closed test, testers only</small></span></a></p>

<p class="get-note">The Google Play link only works for testers. To join the test group, email <a href="mailto:hexagon@56k.guru?subject=Kvick%20tester">hexagon@56k.guru</a> first.</p>

## Install the APK from GitHub

1. On the phone, open the [latest release](https://github.com/Hexagon/kvick/releases) and expand **Assets**.
2. Pick one file:
   - **`kvick-<version>.apk`**: recommended. Includes the on-device model on phones that have Gemini Nano (Pixel 9
     and later, newer Galaxy phones).
   - **`kvick-<version>-foss.apk`**: no Google code at all, and so no on-device model. Everything else is the same.
3. Open the downloaded file. Android asks you to allow installs from your browser the first time: allow it, go back
   and tap **Install**.
4. Play Protect may warn that the app is unknown, because it is not from the Play Store yet. Choose **More details →
   Install anyway**.

Requires Android 10 or later. You cannot switch between the two files without uninstalling first.

### Check the signature (optional)

Both APKs are signed with the same key, and the release includes `SHA256SUMS`. The signing certificate's SHA-256
fingerprint is:

```
35:1B:C8:05:B1:E2:69:D5:48:91:D5:F7:98:63:B9:01:98:29:60:73:93:9B:C4:B6:21:C4:FA:49:8D:C7:2E:68
```

With the Android SDK: `apksigner verify --print-certs kvick-<version>.apk`. In
[AppVerifier](https://github.com/soupslurpr/AppVerifier), the package name is `guru.k56.kvick`.

## Get updates automatically with Obtainium

[Obtainium](https://github.com/ImranR98/Obtainium) installs and updates apps straight from GitHub Releases.

**[Add Kvick to Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Hexagon/kvick)**
(open on the phone, with Obtainium installed), or by hand:

1. Install Obtainium, tap **Add app** and paste `https://github.com/Hexagon/kvick`.
2. Leave **Include prereleases** off: releases from 0.1.0 are regular releases. Turn it on only to get test builds
   as well.
3. To get the foss build, set the APK filter to `foss`. Otherwise leave it empty, and pick the file without `foss`
   when asked.

## Windows (preview)

Each release also has Kvick for Windows: the same commands, packs and `rules.toml`, in the
tray, opened with a keyboard shortcut from anywhere. Windows 10 or 11, 64-bit. It includes its own Java runtime;
nothing else to install.

### Install with winget

In a terminal (PowerShell or Command Prompt):

```powershell
winget install Hexagon.Kvick
```

Then start **Kvick** from the Start menu. It opens its settings and stays in the tray. Press **Ctrl+Alt+K** anywhere to
open the input box. [Setup on Windows](/setup/#windows)

To update, run `winget upgrade Hexagon.Kvick`. A new version can reach winget a little later than GitHub, because
each one is reviewed first. [winget](https://learn.microsoft.com/windows/package-manager/winget/) is included in
Windows 11 and current versions of Windows 10.

### Install from GitHub

1. Open the [latest release](https://github.com/Hexagon/kvick/releases) and download one file:
   - **`kvick-<version>-windows.msi`**: installs for your user only, without admin rights, with a Start menu entry.
   - **`kvick-<version>-windows.zip`**: portable. Unzip it anywhere and run `Kvick.exe`.
2. Windows SmartScreen warns that the app is unrecognized, because it is not code-signed yet. Choose **More info →
   Run anyway**. It asks once.
3. Kvick starts in the tray and opens its settings. Press **Ctrl+Alt+K** anywhere to open the input box.

To update, install the new MSI over the old one, or replace the folder.

## Coming later

| Where | Status |
| ----- | ------ |
| [Google Play](https://play.google.com/store/apps/details?id=guru.k56.kvick) | In closed testing, for testers only. Want to join? Email [hexagon@56k.guru](mailto:hexagon@56k.guru?subject=Kvick%20tester). |
| F-Droid | Later. Built by F-Droid from the source code. |
| Code-signed Windows build | After the Windows preview has been tested. |

Watch [Hexagon/kvick](https://github.com/Hexagon/kvick) on GitHub (Watch → Custom → Releases) to hear about new
versions.

## After installing

Open Kvick once. Its settings recommend **one** way to open it: the assistant gesture (recommended), a search bar on
the home screen, or the Samsung side key. See [Setup](/setup/).
