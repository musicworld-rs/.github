# musicworld-rs

[![Download Android APK](https://img.shields.io/github/v/release/musicworld-rs/android?style=for-the-badge&logo=android&logoColor=white&label=Download%20Android%20APK&color=3DDC84)](https://github.com/musicworld-rs/android/releases/latest)
[![Core CI](https://img.shields.io/github/actions/workflow/status/musicworld-rs/core/ci.yml?branch=main&style=for-the-badge&logo=rust&logoColor=white&label=Core%20CI)](https://github.com/musicworld-rs/core/actions/workflows/ci.yml)
[![Android CI](https://img.shields.io/github/actions/workflow/status/musicworld-rs/android/ci.yml?branch=main&style=for-the-badge&logo=kotlin&logoColor=white&label=Android%20CI)](https://github.com/musicworld-rs/android/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-5E35B1?style=for-the-badge&logo=apache&logoColor=white)](https://github.com/musicworld-rs/core/blob/main/LICENSE)

An independent, clean-room Rust preservation project recreating **Music World** (Com2uS, 2007) — the rhythm game originally pre-installed on the **LG Cookie / Cookie Fresh (GS290)** feature phone.

Every repository under this organization contains **zero copyrighted assets**. To play, bring your own raw compressed `MusicWorld.pxo` (straight off an LG GS290) or `uncompressed.pxo`.

---

## Repositories

| Repository | Status | Description |
|---|---|---|
| [`core`](https://github.com/musicworld-rs/core) | Active | Core Rust engine (`mw-pxo`, `mw-core`), cross-platform desktop app (`mw-app`), and WebAssembly browser build (`mw-web`) |
| [`android`](https://github.com/musicworld-rs/android) | Active | Native Android app (Material 3 Expressive) wrapping `mw-core` and `mw-pxo` via Rust JNI for touchscreen play with hardware haptics and FLAC/SoundFont audio |

---

## What Works Today

- **Raw `PXO4` Loading:** Built-in clean-room 8 KB paged LZ77 decompressor for raw `MusicWorld.pxo` (and pre-decompressed `uncompressed.pxo`), extracting all sprites, system bitmap fonts, 30 beatmaps, 15 MIDIs, and 7 WAV SFX at runtime.
- **1:1 Engine & Renderer:** Exact `240×400` RGB565 software renderer (7 blend modes, 2× scale, brightness curves), native 20 Hz (`50 ms`) cadence, and all gameplay mechanics — Tap, 3-hit Big Tuney, 16-direction Drag, Bonus Scratch, Fever ×2, DJ Mode, Crazy Mode, and all 4 multi-part bosses.
- **Visual Parity:** All 33 menu, cutscene, pause, result, and game-over screens verified at **95.3%–100.0% exact pixel match** against an ARM emulator oracle.
- **Audio:** Supports optional lossless LG Cookie Fresh hardware `.flac`/`.wav` recordings for 100% phone-accurate music, with automatic pure-Rust `.sf2` General MIDI synthesis fallback (`rustysynth`) plus all 7 PXO WAV SFX.
- **Saves:** Binary-compatible 4,096-byte `MusicWorld.txt` persistence (plus optional `--unlock-all`).

### Honest Notes & Limitations

- **Gameplay & mechanic quirks:** While mechanics are mapped directly from the original binary, some edge-case interactions or device-specific quirks (such as modern high-polling-rate mice/touchscreens vs. the original LG GS290 resistive screen) may still behave slightly differently occasionally. If you spot anything off, please [report it in Issues](https://github.com/musicworld-rs/core/issues)!
- **SoundFont MIDI accuracy:** Without hardware `.flac` recordings, live `.sf2` synthesis sounds close to the phone but is not 100% identical — the community GS290 SoundFont is a partial reconstruction and `rustysynth` differs from the phone's internal firmware synth DSP.
- **WebAssembly frontend (`mw-web`):** Currently supports `.pxo` + optional `.sf2` MIDI drag-and-drop (hardware `.flac` drop support is not wired into the web build yet).
- **Platform testing:** Primarily tested on Windows desktop and modern Chromium/Firefox browsers; macOS and Linux desktop reports and fixes are very welcome.

---

## Contributing

Contributions are welcome via Pull Requests — see [`CONTRIBUTING.md`](https://github.com/musicworld-rs/core/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/musicworld-rs/core/blob/main/AGENTS.md) in `core`.

All code is licensed under **Apache-2.0**. Pull requests must never include copyrighted game or audio files (enforced automatically by CI).

---

## Credits & Disclaimer

- **Original Game:** *Music World* by **Com2uS** (2007) — credited team: Mingyu Kim, Jiyoung Shin, Hyungun Cho, and Sarah Choi.
- **Preservation, Reverse Engineering & Hardware Recordings:** **[Buu342](https://github.com/buu342)** ([Music World RE write-up](https://buu342.me/blog/projects/00-MusicWorldRE.html)).
- **LG GS290 SoundFont:** **William B. Santos**, with ongoing refinements by **Buu342**.

*`musicworld-rs` is an unofficial fan preservation project and is not affiliated with, endorsed by, or associated with Com2uS or LG Electronics. All original game assets and trademarks remain the property of their respective owners.*
