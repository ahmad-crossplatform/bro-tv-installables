# Bro: TV installables

Download links for Bro: TV packages that are installed by hand, outside an app store. Releases are on the [Releases](../../releases) page; each one lists the build it came from and SHA-256 checksums.

**Bro: TV is a media player. It includes no channels, films or playlists.** You add your own source (an Xtream login or an M3U link) from a service you already have. You are responsible for what you watch.

This repository holds built packages only. The app's source code is not published here.

## Files

| File | For |
|---|---|
| `BroTV-<version>-arm64.apk` | Android phones and TVs, Fire TV Stick 4K and Max, Shield. Use this one first. |
| `BroTV-<version>-universal.apk` | Older 32-bit sticks and other devices the arm64 file does not install on. |
| `BroTV.wgt` | Samsung TVs (Tizen), for the community catalogue; needs Developer Mode and your own Samsung certificate. |

Not every file appears in every release.

## Installing on Android
- **Phone:** open the file, allow "install unknown apps" for the app you opened it with, and tap Install. Later releases install over the top and keep your data.
- **Fire TV or Android TV:** install the free Downloader app, enter the link to the APK, and install. On Fire TV, allow "Install unknown apps" for Downloader first.

## Checking a download
Compare the file's SHA-256 with the value in the release notes:

    shasum -a 256 BroTV-1.0.0-vc5-arm64.apk

Android APKs are signed with the app's own key. Do not install a copy from anywhere else.

## Licence
All rights reserved. The packages may be installed and used, but not modified or redistributed.

Bro: TV is a product of Crosshorizons Jordan. Privacy policy and support: https://bro-tv-28a69.web.app/
