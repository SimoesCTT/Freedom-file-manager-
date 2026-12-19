![Freedom File Manager](assets/banner.svg)

# Freedom File Manager


<!-- payhip-funnel -->
> **▶ Get Freedom File Manager ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/c8OYR?utm_source=github&utm_medium=readme&utm_campaign=Freedom-file-manager-) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

**A file manager that cannot phone home.** No ads, no trackers, no account — and no `INTERNET` permission at all, so the app has no network capability to abuse.

[![CI](https://github.com/SimoesCTT/Freedom-file-manager-/actions/workflows/ci.yml/badge.svg)](https://github.com/SimoesCTT/Freedom-file-manager-/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/SimoesCTT/Freedom-file-manager-)](https://github.com/SimoesCTT/Freedom-file-manager-/releases)
[![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-blue.svg)](LICENSE)

## Features

- Browse internal and external storage roots with full storage access
- Folders-first alphabetical view, hidden-file toggle, light/dark Material 3 theme
- Multi-select with rename, delete, copy, move and paste
- Create folders, view file details, open files with any installed app
- ZIP support built in: extract archives and compress selections
- No ads, no analytics, no network permission — nothing to consent to

## Install

Download the APK from the [Releases page](https://github.com/SimoesCTT/Freedom-file-manager-/releases) and open it on your Android device (allow installing from your browser/files app when prompted). Also published on RuStore, and coming to [itch.io](https://amexsimoesgmailcom.itch.io/) as a $2.99 packaged build that supports development — the GPL-3.0 source stays free here either way.

> The release workflow attaches a debug-signed APK because the release keystore is kept locally by the maintainer, not in CI.

## Permissions

| Permission | Why |
|---|---|
| `MANAGE_EXTERNAL_STORAGE` | Browse and modify all files; without it a file manager only sees its own sandbox |
| `READ_EXTERNAL_STORAGE` | Fallback for older Android versions |
| `WRITE_EXTERNAL_STORAGE` | Fallback for Android 9 and below |

**No `INTERNET` permission is requested.** Verify it yourself in `app/src/main/AndroidManifest.xml`.

## Build from source

Requires JDK 17+ and the Android SDK (compileSdk 34).

```bash
git clone https://github.com/SimoesCTT/Freedom-file-manager-.git
cd Freedom-file-manager-
./gradlew assembleDebug
```

Package: `com.free.files` · minSdk 24 · targetSdk 34 · Kotlin

## Licence

GPL-3.0-or-later — see [LICENSE](LICENSE) and [LICENSING.md](LICENSING.md).

Part of the SimoesCTT catalogue: [GitHub](https://github.com/SimoesCTT) · [itch.io store](https://amexsimoesgmailcom.itch.io/) · [signed RPM/DEB repo](https://simoesctt.github.io/packages/)
