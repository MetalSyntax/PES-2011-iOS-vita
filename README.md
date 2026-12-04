<h1 align="center">
  <img src="extras/livearea/pic0.png" alt="Pro Evolution Soccer 2011 PS Vita Banner" width="700"><br>
  Pro Evolution Soccer 2011 · PS Vita Port
</h1>

<p align="center">
  <b>Native port of Pro Evolution Soccer 2011 (Konami) for PlayStation Vita and PlayStation TV.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PS%20Vita%20%7C%20PS%20TV-003791.svg?style=flat-square&logo=playstation" alt="Platform" />
  <img src="https://img.shields.io/badge/Origin-iOS-000000.svg?style=flat-square&logo=apple" alt="Origin" />
  <img src="https://img.shields.io/badge/Title%20ID-PSVPES11I-ff69b4.svg?style=flat-square" alt="Title ID" />
  <img src="https://img.shields.io/badge/Engine-Konami%20%28iOS%20native%29-brightgreen.svg?style=flat-square" alt="Engine" />
  <img src="https://img.shields.io/badge/Renderer-vitaGL%20%28GLES%201.1%29-orange.svg?style=flat-square" alt="Renderer" />
  <img src="https://img.shields.io/badge/Status-In--game%20%28beta%20v0.1%29-yellow.svg?style=flat-square" alt="Status" />
</p>

<p align="center">
  <a href="#-description">Description</a> •
  <a href="#-features">Features</a> •
  <a href="#-controls">Controls</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-known-issues">Known Issues</a> •
  <a href="#-building-from-source">Build</a> •
  <a href="#-credits">Credits</a>
</p>

---

## 📖 Description

An unofficial, native **iOS-to-PS Vita wrapper port** of *Pro Evolution Soccer 2011* (iOS v1.3.0, originally published by **Konami**). There is no Android `.so` and no JNI here: this port ships its own **Mach-O loader** and **Objective-C runtime** that map the official armv6 iOS executable (`PES2011`, from the 1.3.0 IPA) into PS Vita RAM and replace the Apple frameworks it uses (Foundation, UIKit, OpenGL ES, AudioToolbox/OpenAL, StoreKit stubs) with native implementations on top of **vitaGL**, **OpenAL** and the Vita system libraries.

---

## 🎮 Status & Playability

**Status: In-game (beta)** — tested on physical PS Vita hardware. The title screen, menus, and team-selection screens work, and an Exhibition match runs at ~30 FPS, with known bugs and visual glitches (see [Known Issues](#-known-issues)).

- [x] **Mach-O loader & ObjC runtime**: maps the armv6 image at `0x98000000` with rebase data and import slots generated from the IPA by `tools/ios_prep.py`. *Verified on console.*
- [x] **Graphics**: OpenGL ES 1.x → **vitaGL** (`SOFTFP_ABI=1`). The game draws a 320×480 portrait framebuffer that is rotated to landscape (default: landscape right) and shown at 960×544 (original aspect with side bars is the default; full screen is an option). *Verified on console.*
- [x] **Touch & Controls**: the physical buttons drive the game through `controls.txt` (left stick as a virtual joystick, Cross, Circle/Square). *Verified on console.*
- [x] **Options menu** (Select + Start): screen size, filter, MSAA, rotation, and hide virtual controls, saved to `options.txt`. *Verified on console.*
- [x] **Match**: the Exhibition match starts and runs at ~30 FPS on physical hardware; the player and ball models no longer deform after the skinning/rebase fixes. *Verified on console.*
- [ ] **Known bugs & glitches**: visual glitches (such as hair/lighting and set-piece tints) are still under active investigation.
- [ ] **Audio**: music and sound effects are wired up (AudioFile callbacks decoded with mpg123, OpenAL). Not confirmed on console yet.
- [ ] **Saves**: not confirmed on console yet.

---

## ✨ Features

| Feature | Status | Notes |
| :--- | :---: | :--- |
| Boots to gameplay | ✅ | Title screen, menus, team selection and an Exhibition match verified on hardware |
| Graphics / renderer | 🟡 | vitaGL, GLES 1.x; ~30 FPS in-game with known visual glitches |
| Audio & music | 🧪 | AudioFile callbacks (mpg123) over OpenAL; not confirmed on console |
| Video / cutscenes | ➖ | Not documented in this port |
| Physical buttons | 🟡 | Cross, Circle and Square verified; Start not confirmed; Triangle, D-pad and shoulder buttons are not mapped |
| Analog sticks / camera | ✅ | Left stick is a virtual joystick that moves the player |
| Touch screen | ✅ | Touch input for menus and match |
| Button remapping / port menu | ✅ | Select + Start options menu (screen size, filter, MSAA, rotation, hide controls); no button remapping |
| Save data | 🧪 | Saves go to `Documents/database/save.bin`; not confirmed on console |
| Native trophies | ➖ | Not implemented |
| Languages | ➖ | Not documented in this port |
| Performance | 🟡 | ~30 FPS in-game on physical PS Vita hardware (with known bugs and visual glitches) |
| Online / IAP / ads | ➖ | StoreKit is stubbed (`source/storekit.c`), so there are no in-app purchases |
| PS TV | 🧪 | Listed in the platform badge; no separate PS TV test recorded |

Legend: `✅ Working (verified on console) · 🧪 Implemented, not yet verified on console · 🟡 Partial · ❌ Not working · ➖ Not applicable · ❔ Not documented yet`

---

## 🎯 Controls

Physical buttons are translated into touches at the positions in `ux0:data/pes2011ios/controls.txt` (480×320 game coordinates, origin top-left). Up to 6 lines; edit it over FTP and restart the game to change them.

| Input | Action | Status |
| :---: | :--- | :---: |
| **Front Touchscreen** | Touch input for menus and match | ✅ Working |
| **Left Stick** | Virtual joystick at (101, 220), radius 45: moves the player | ✅ Working |
| **Cross (✖)** | Touch at (358, 274) (button A in the game) | ✅ Working |
| **Circle (●) / Square (◼)** | Touch at (440, 238) (button B in the game) | ✅ Working |
| **Start** | Touch at (15, 15) (in-game pause) | 🧪 Not confirmed |
| **Select + Start** | Options menu (see below) | ✅ Working |

> [!TIP]
> Only the left stick, Cross, Circle, Square and Start are mapped in `controls.txt`. Triangle, D-pad and shoulder buttons are not mapped in this build.

### Options menu (Select + Start)

Hold **Select + Start** in game. The game stays paused behind a translucent panel. **Up/Down** moves between rows, **Left/Right** or **Cross** changes the value, **Circle** or **Start** saves and closes.

| Row | Values | Notes |
| :--- | :--- | :--- |
| **Screen size** | ORIGINAL ASPECT · FULL SCREEN | Default: original aspect (816×544 with side bars). Full screen stretches to 960×544. |
| **Screen filter** | BILINEAR (SMOOTH) · SHARP BILINEAR | Default: sharp. |
| **Anti-aliasing (MSAA)** | OFF · 2X · 4X | Applies after restarting the game. |
| **Rotation** | NONE · LANDSCAPE RIGHT · LANDSCAPE LEFT | Default: landscape right. |

Settings are saved to `ux0:data/pes2011ios/options.txt`, which can be edited by hand: `filter=bilinear|sharp`, `msaa=0|2|4`, `rotation=0|1|2`, `stretch=0|1`.

---

## 📋 Prerequisites

1. **CFW & Plugins**: PS Vita on Custom Firmware (**Enso 3.60 / 3.65** recommended) with `kubridge` under `*KERNEL` in `ur0:tai/config.txt`:
   ```ini
   *KERNEL
   ur0:tai/kubridge.skprx
   ```
2. **Shader Compiler**: `libshacccg.suprx` must be in `ur0:data/` (extract it with **ShaRKBR33D**).
3. **Game Files**: a decrypted **PES 2011 1.3.0** iOS `.ipa` (FairPlay `cryptid 0`). Open it as a ZIP and extract `Payload/PES2011.app/`. Then run `tools/stage_data.sh` on a PC (see [Build Instructions](#-building-from-source)): it generates `rebase.bin`, `binds.bin` and the `nib.txt` menu table from the executable, and converts the music to `.ogg` (needs `ffmpeg`). Other versions will not match the generated tables.

---

## 📦 Installation

1. **Copy to the Vita** (`ux0:data/pes2011ios/`):
   ```
   ux0:data/pes2011ios/
     game_app/      the contents of Payload/PES2011.app/ (PES2011 executable, data, sounds)
     rebase.bin     rebase table generated from the executable
     binds.bin      import table generated from the executable
     nib.txt        precompiled MainWindow nib (generated by stage_data.sh)
     nibs/          precompiled view-controller nibs (generated by stage_data.sh)
     controls.txt   button -> touch mapping, editable without recompiling
     options.txt    created automatically by the options menu
     Documents/     created automatically — your save games (Documents/database/save.bin)
     logs/          created automatically — pes2011ios_NNN.log, one per run
   ```
2. **Install VPK**: install `pes2011ios.vpk` (Title ID `PSVPES11I`) with VitaShell.

### Final File Structure in `ux0:data/pes2011ios/`

```text
ux0:data/pes2011ios/
├── game_app/      <- Payload/PES2011.app contents from the decrypted IPA
├── rebase.bin     <- Rebase table generated from the executable
├── binds.bin      <- Import table generated from the executable
├── nib.txt        <- Precompiled MainWindow nib (stage_data.sh)
├── nibs/          <- Precompiled view-controller nibs (stage_data.sh)
├── controls.txt   <- Button -> touch mapping (editable)
├── options.txt    <- Options menu settings (created automatically)
├── Documents/     <- Save games (Documents/database/save.bin)
└── logs/          <- pes2011ios_NNN.log, one per run
```

### ⚙️ Options

Settings are saved to `ux0:data/pes2011ios/options.txt` by the Select + Start menu (see [Options menu](#options-menu-select--start)). The file can be edited by hand: `filter=bilinear|sharp`, `msaa=0|2|4`, `rotation=0|1|2`, `stretch=0|1`.

---

## 🐛 Known Issues

- **Purple/red set-piece colours**: during kick-offs and corners the ball and players are tinted and the tint does not go away. Console run #8 still showed it after a fix to the texture-unit state in the present path; diagnostic logging was added to chase the state changes. The v0.1 build still writes that `DIAG` logging to the log file.
- **Audio and saves**: not confirmed on console yet.
- **Online features disabled**: StoreKit is stubbed (`source/storekit.c`), so there are no in-app purchases.
- **Logs** are written to `ux0:data/pes2011ios/logs/` for every run. **Crash dumps** are written by the system to `ux0:data/` (not to the game folder).

---

## 🔨 Building from Source

### Prerequisites

- [VitaSDK](https://vitasdk.org/) (`$VITASDK`, softfp) with `vitashark`, `openal`, `mpg123`, `vorbis`/`ogg`, `freetype`, `libpng`, `zlib`, `bzip2` and `kubridge`. vitaGL is vendored and built with `SOFTFP_ABI=1`.
- CMake 3.14+, Python 3 (for the tools), `ffmpeg` (for the music conversion).
- The decrypted `Payload/PES2011.app` folder, linked as `game_app` in the repo root (never committed).

### Compilation Commands

```bash
git clone https://github.com/MetalSyntax/PES-2011-iOS-vita.git
cd PES-2011-iOS-vita
ln -s /path/to/Payload/PES2011.app game_app

# Stage the console data into ux0_data/pes2011ios/
# (copies the bundle, generates rebase.bin / binds.bin / nib.txt, converts music to .ogg)
tools/stage_data.sh

# Build eboot.bin / pes2011ios.vpk
export VITASDK=$HOME/vitasdk
cmake -S . -B build
cmake --build build
```

### Deploy & Debug (over VitaShell FTP)

```bash
python3 -I tools/deploy_data.py          # upload ux0_data/pes2011ios/ (rebase.bin, binds.bin and nib.txt always re-sent)
python3 -I tools/deploy_data.py --logs   # fetch logs and crash dumps into ./logs/
```

A crash PC in `0x98xxxxxx` minus `0x98000000` is the address in the Mach-O: look it up with `python3 -I tools/annotate.py`. A data address below `0x02000000` means a missing rebase (see `report.txt`). Architecture and progress notes: [`PORTING_PLAN.md`](PORTING_PLAN.md) and [`port_progress.md`](port_progress.md).

---

## 📁 Project Structure

- `source/`: Mach-O loader, Objective-C/UIKit runtime, vitaGL renderer, OpenAL/AudioFile audio layer, StoreKit stubs (`storekit.c`), input.
- `tools/`: `stage_data.sh`, `ios_prep.py` (rebase and binds tables), `deploy_data.py` (FTP upload / log fetch), `annotate.py`.
- `vendor/vitaGL/`: vitaGL built from source.
- `extras/livearea/`: LiveArea assets.
- `game_app/`: local link to the decrypted `PES2011.app` (never committed).
- `PORTING_PLAN.md`: Architecture and plan. `port_progress.md`: progress log.

---

## 📜 Disclaimer

**Pro Evolution Soccer** is a registered trademark of **Konami Digital Entertainment**. The work presented in this repository is unofficial and is not produced, endorsed, or sanctioned by Konami or any affiliated entities.

This software does NOT contain original game code, binaries, copyrighted graphics, or game assets. The authors do not promote or condone piracy in any way. To play, you must provide your own legally obtained, **decrypted** copy of the iOS `.ipa`.

---

## ☕ Support My Work

This project is **free** and will stay free. If you enjoy it, a tip from **$1** helps me keep porting games to the PS Vita:

<p align="center">
  <a href="https://ko-fi.com/metalsyntax"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
</p>

- **Ko-fi:** [ko-fi.com/metalsyntax](https://ko-fi.com/metalsyntax)
- **PayPal:** [paypal.me/MetalSyntax](https://paypal.me/MetalSyntax)
- **Bitcoin (BTC):** `133HdCsaWxdjTfmwpgGVykByhNBV338uRc`

**Ko-fi supporters get:**
- **Early access** to new ports before their public release (test builds of upcoming projects).
- **Data preparation scripts and step-by-step guides** to set up your own game files for each new port.
- A say in which games I port next.

> Game files are never distributed. You always need your own legally obtained copy of the game.

---

## 👥 Credits

- **Pro Evolution Soccer 2011** is intellectual property of **Konami Digital Entertainment**.
- **vitaGL** graphics library by [Rinnegatamante](https://github.com/Rinnegatamante/vitaGL).
- **kubridge** plugin by [Bythos](https://github.com/bythos14/kubridge).
- **mpg123**, **libvorbis**, **FreeType**, **libpng** and **zlib** projects.
- The **iOS Mach-O loader** is based on [`ios-loader-boilerplate`](https://github.com/MetalSyntax/ios-loader-boilerplate) and [`Inotia2-vita`](https://github.com/MetalSyntax/Inotia2-vita); the shared iOS runtime and options menu come from [`HAWX-vita`](https://github.com/MetalSyntax/HAWX-vita) and [`Ferrari-GT-Evolution-vita`](https://github.com/MetalSyntax/Ferrari-GT-Evolution-vita).
- Special thanks to the PS Vita homebrew and porting community.

---

## 📄 License

The loader code is licensed under the MIT license — see the [LICENSE](LICENSE) file (`Copyright (C) 2021 Andy Nguyen`, as stated in that file). The game, its assets and its executable are not distributed with this project.
