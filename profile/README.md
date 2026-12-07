<div align="center">
  <img src="https://raw.githubusercontent.com/musicworld-rs/android/main/app/src/main/res/drawable-nodpi/app_logo.png" alt="Music World RS" width="104" />
  <h1>musicworld-rs</h1>
  <p><strong>Independent, clean-room Rust preservation rewrite of <em>Music World</em> (Com2uS, 2007) — originally pre-installed on the LG Cookie / Cookie Fresh (GS290)</strong></p>

  <p>
    <a href="https://musicworld-rs.github.io/play/"><img src="https://img.shields.io/badge/Play%20in%20Browser-WebAssembly-325EE6?style=for-the-badge&logo=webassembly&logoColor=white" alt="Play in Browser" /></a>
    <a href="https://github.com/musicworld-rs/android/releases/latest"><img src="https://img.shields.io/github/v/release/musicworld-rs/android?style=for-the-badge&logo=android&logoColor=white&label=Download%20Android%20APK&color=3DDC84" alt="Download Android APK" /></a>
    <a href="https://github.com/musicworld-rs/core/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/musicworld-rs/core/ci.yml?branch=main&style=for-the-badge&logo=rust&logoColor=white&label=Core%20CI" alt="Core CI" /></a>
    <a href="https://github.com/musicworld-rs/android/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/musicworld-rs/android/ci.yml?branch=main&style=for-the-badge&logo=kotlin&logoColor=white&label=Android%20CI" alt="Android CI" /></a>
    <a href="https://github.com/musicworld-rs/core/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-5E35B1?style=for-the-badge&logo=apache&logoColor=white" alt="Apache-2.0 License" /></a>
  </p>
</div>

> [!IMPORTANT]
> Every repository under this organization contains **zero copyrighted assets**. To play, bring your own legitimately obtained `MusicWorld.pxo` (raw compressed straight off an LG GS290, or `uncompressed.pxo`).

---

## Repositories

| Repository | Platform | Description | Download / Docs |
|---|---|---|---|
| [**`core`**](https://github.com/musicworld-rs/core) | Windows · Linux · macOS · Web | Clean-room Rust engine (`mw-pxo`, `mw-core`), desktop app (`mw-app`), and WebAssembly browser build (`mw-web`) | [Getting Started](https://github.com/musicworld-rs/core/blob/main/docs/GETTING_STARTED.md) |
| [**`android`**](https://github.com/musicworld-rs/android) | Android 8.0+ | Native **Material 3 Expressive** Android app wrapping `mw-core` + `mw-pxo` via Rust JNI with hardware haptics and FLAC/SoundFont audio | [**Latest APK**](https://github.com/musicworld-rs/android/releases/latest) |
| [**`musicworld-rs.github.io`**](https://github.com/musicworld-rs/musicworld-rs.github.io) | Web (GitHub Pages) | Official project website and live client-side WebAssembly player (`mw-web`) — bring your own `MusicWorld.pxo` | [**Play Online**](https://musicworld-rs.github.io/play/) |

---

## What Works Today

- **Raw `PXO4` Loading:** Built-in clean-room 8 KB paged LZ77 decompressor for raw `MusicWorld.pxo` (and pre-decompressed `uncompressed.pxo`), extracting all sprites, system bitmap fonts, 30 beatmaps, 15 MIDIs, and 7 WAV SFX at runtime.
- **1:1 Engine & Renderer:** Exact `240×400` RGB565 software renderer (7 blend modes, 2× scale, brightness curves), native 20 Hz (`50 ms`) cadence, and all gameplay mechanics — Tap, 3-hit Big Tuney, 16-direction Drag, Bonus Scratch, Fever ×2, DJ Mode, Crazy Mode, and all 4 multi-part bosses.
- **Visual Parity:** All 33 menu, cutscene, pause, result, and game-over screens verified at **95.3%–100.0% exact pixel match** against an ARM emulator oracle.
- **Audio:** Plays embedded PXO `.wav` sound effects out of the box; supports optional lossless LG Cookie Fresh hardware `.flac`/`.wav` recordings for 100% phone-accurate music, with automatic pure-Rust `.sf2` General MIDI synthesis fallback (`rustysynth`).
- **Saves:** Binary-compatible 4,096-byte `MusicWorld.txt` persistence shared across desktop, Android, and original LG GS290 hardware.

> [!NOTE]
> **Honest Notes & Limitations**
> - **Gameplay & mechanic quirks:** While mechanics are mapped directly from the original binary, some edge-case interactions or device-specific quirks (such as modern high-polling-rate mice/touchscreens vs. the original LG GS290 resistive screen) may still behave slightly differently occasionally. If you spot anything off, please [report it in Issues](https://github.com/musicworld-rs/core/issues)!
> - **SoundFont MIDI accuracy:** Without hardware `.flac` recordings, live `.sf2` synthesis sounds close to the phone but is not 100% identical — the community GS290 SoundFont is a partial reconstruction and `rustysynth` differs from the phone's internal firmware synth DSP.
> - **WebAssembly (`mw-web`):** Currently supports `.pxo` + optional `.sf2` MIDI drag-and-drop (hardware `.flac` drop support is not wired into the web build yet).

---

## Contributing

Contributions are welcome via Pull Requests — see [`CONTRIBUTING.md`](https://github.com/musicworld-rs/core/blob/main/CONTRIBUTING.md) and [`AGENTS.md`](https://github.com/musicworld-rs/core/blob/main/AGENTS.md). All code is licensed under **Apache-2.0**, and CI automatically blocks copyrighted assets.

---

## Credits & Disclaimer

- **Original Game:** *Music World* by **Com2uS** (2007) — credited team: Mingyu Kim, Jiyoung Shin, Hyungun Cho, and Sarah Choi.
- **Preservation, Reverse Engineering & Hardware Recordings:** **[Buu342](https://github.com/buu342)** ([Music World RE write-up](https://buu342.me/blog/projects/00-MusicWorldRE.html)).
- **LG GS290 SoundFont:** **William B. Santos**, with ongoing refinements by **Buu342**.

*`musicworld-rs` is an unofficial fan preservation project and is not affiliated with, endorsed by, or associated with Com2uS or LG Electronics. All original game assets and trademarks remain the property of their respective owners.*
