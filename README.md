<p align="center"><img src="assets/banner.svg" alt="AssetStudio for Android banner" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">AssetStudio for Android</h1>

<p align="center">Experimental .NET for Android port of AssetStudio to pick a folder and export supported Unity assets on-device.</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square" alt="Platform: Android">
  <img src="https://img.shields.io/badge/.NET-C%23-512BD4?style=flat-square" alt=".NET / C#">
  <img src="https://img.shields.io/badge/status-experimental-orange?style=flat-square" alt="Status: experimental">
  <a href="https://github.com/FoxCoderGit/assetstudio-android/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/assetstudio-android?style=flat-square" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License: MIT">
</p>

<p align="center">
  <a href="https://github.com/Perfare/AssetStudio">Upstream AssetStudio</a> ·
  <a href="#-build">Build</a> ·
  <a href="#-scope-and-limitations">Scope &amp; limitations</a> ·
  <a href="NOTICE.md">NOTICE.md</a>
</p>

> **Status: experimental.** This is source for an experimental port, not a ready-to-distribute production Release APK. Debug compilation was verified; runtime validation on devices and a complete dependency/security review remain separate work.

## ✨ What it does

An experimental .NET for Android port of [AssetStudio](https://github.com/Perfare/AssetStudio). Choose a folder through Android's Storage Access Framework and export supported Unity objects using a foreground service with progress reporting — on the device itself, with no separate AssetStudio checkout required: the app project references the included C# core.

| Highlight | Details |
| --- | --- |
| 📁 Folder picking | Via Android's Storage Access Framework |
| ⚙️ Background export | Foreground service with progress reporting |
| 🧩 Export paths | Texture, text, audio and raw-object paths |
| 📱 Bundled ABIs | Android texture libraries for **arm64-v8a** and **x86_64** (other ABIs are not supplied) |
| 🎯 Minimum Android | API 24 |

## 🔨 Build

Install .NET SDK 10, its Android workload and a supported Android SDK/JDK:

```sh
dotnet workload install android
dotnet build AssetStudio.Android/AssetStudio.Android.csproj -c Debug
```

- Minimum Android API is 24.
- `build_debug.cmd` and `install_debug.cmd` provide Windows shortcuts.
- Debug APKs appear in the normal .NET Android `bin/Debug` output.

### Native decoders

To reproduce the included native decoders, install Android NDK r27+ and CMake/Ninja:

```sh
python tools/build_native.py --ndk /path/to/ndk
```

Use `--cmake` / `--ninja` to specify executable paths. The linker uses 16 KB ELF alignment; both bundled ABIs were rebuilt from the included sources.

## 🗂️ Repository layout

| Path | Contents |
| --- | --- |
| `AssetStudio.Android/` | The Android layer |
| `AssetStudio-0.16.47/` | Upstream C# code |
| `tools/build_native.py` | Rebuilds the included native decoders |

## ⚠️ Scope and limitations

- Actual export support depends on the Unity version, object and decoder availability. Some formats and optional FBX/FMOD-backed operations may fail or fall back to raw data. This initial publication is not a compatibility guarantee for every Unity asset.
- The public snapshot upgrades the imaging utility to .NET 8 and current-compatible ImageSharp APIs. SixLabors dependencies have their own terms, separate from the MIT source: see <https://sixlabors.com/pricing/>. The pinned ImageSharp 3.2 package requires an appropriate SixLabors license key for Release builds; no key is bundled.
- Restore/build still reports legacy BitStream framework compatibility and Android API-level analyzer warnings.
- ImageSharp 3.2 also has a published tiled-TIFF issue ([GHSA-v76p-62qx-wwq2](https://github.com/advisories/GHSA-v76p-62qx-wwq2)); this source snapshot is not advertised as a hardened parser for hostile files. Its texture path constructs images from decoded Unity pixels.
- No games, extracted commercial assets, personal exports or signing keys are included. Preserve the upstream notices in [NOTICE.md](NOTICE.md) and LICENSE when redistributing.

---

Русский: экспериментальный перенос AssetStudio на Android с выбором папки и фоновым экспортом.

## More projects by FoxCoderGit

- [adb-scrcpy-orchestrator](https://github.com/FoxCoderGit/adb-scrcpy-orchestrator) — auto-reconnecting multi-device wireless ADB sessions with scrcpy mirrors in a grid.
- [epk3-emoji-pack](https://github.com/FoxCoderGit/epk3-emoji-pack) — compact 64×64 emoji pack format with a Python optimizer and Android Java decoder.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — inspect APK/XAPK/APKM/ZIP files locally in your browser, no upload.
- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — unofficial Telegram client for Android with Python plugins.
