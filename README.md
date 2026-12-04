# p-viz (project-viz)

[![License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/p-viz/l-viz/blob/main/LICENSE)
[![l-viz on crates.io](https://img.shields.io/badge/crates.io-l--viz%20v0.8.5-orange)](https://crates.io/crates/l-viz)
[![Rust](https://img.shields.io/badge/rust-2024%20%2F%201.98%2B-purple)](https://www.rust-lang.org/)

**`p-viz`** is an open-source, GPU-accelerated audio visualization suite written in Rust on **`wgpu`**. It unifies MilkDrop, ShaderToy, ISF 2.0, and native WGSL shaders under a single pure-Rust transpilation core (**`l-viz`**), powering both a terminal TUI visualizer (**`t-viz`**) and a desktop GUI visualizer (**`g-viz`**).

```
                  ┌──────────────────────────────────────────────┐
                  │                 p-viz ecosystem              │
                  └──────────────────────┬───────────────────────┘
                                         │
                 ┌───────────────────────┴───────────────────────┐
                 │                                               │
                 ▼                                               ▼
     ┌───────────────────────┐                       ┌───────────────────────┐
     │         t-viz         │                       │         g-viz         │
     │     (Terminal TUI)    │                       │ (Desktop GUI / SDL3)  │
     └───────────┬───────────┘                       └───────────┬───────────┘
                 │                                               │
                 └───────────────────────┬───────────────────────┘
                                         │
                                         ▼
                             ┌───────────────────────┐
                             │         l-viz         │
                             │ (Core Shader Engine)  │
                             └───────────┬───────────┘
                                         │
          ┌──────────────────────────────┼──────────────────────────────┐
          ▼                              ▼                              ▼
 ┌─────────────────┐            ┌─────────────────┐            ┌─────────────────┐
 │    MilkDrop     │            │    ShaderToy    │            │     ISF 2.0     │
 │ (.milk / HLSL / │            │ (GLSL / JSON /  │            │ (Single- &      │
 │  NS-EEL2 Math)  │            │  Multipass)     │            │  Multi-Pass)    │
 └─────────────────┘            └─────────────────┘            └─────────────────┘
```

---

## Repositories

| Repository | Role | Highlights |
|---|---|---|
| [**`l-viz`**](https://github.com/p-viz/l-viz) | Core shader transpilation & engine library ([crates.io](https://crates.io/crates/l-viz)) | Direct AST-to-WGSL compilation (zero GLSL intermediary) validated by Naga `v30` against a frozen WebGPU render contract. Published as 14 modular workspace crates. |
| [**`g-viz`**](https://github.com/p-viz/g-viz) | Desktop GUI visualizer (SDL3 + `wgpu` + Dear ImGui) | Fullscreen/windowed visualizer with collapsible ImGui panels, 6 tri-color themes (led by `p-viz` Neon Sunset), resolution scaling (`720p` default up to `Native`), native file/folder dialogs, drag-and-drop, and live FFT tuning. |
| [**`t-viz`**](https://github.com/p-viz/t-viz) | Terminal TUI visualizer (`wgpu` headless + Unicode grid) | GPU-rendered shaders downsampled to Unicode character cells in your terminal, complete with help overlay, transient HUD pills, and `--retro` Amiga demoscene mode (copper raster bars, mirrored VU wings, Fairlight intro MOD, glitch decrunching, rotating text effects). |
| [**`p-viz-preset-pack`**](https://github.com/p-viz/p-viz-preset-pack) | Community shader preset corpus | Over **10,400** verified presets across MilkDrop (`.milk`), ShaderToy (`.glsl`/`.json`/`.zip`), and ISF 2.0 (`.fs`), maintained separately to respect original authors' licenses. |

---

## Key Capabilities

### Unified Shader Ecosystem (`l-viz`)
- **MilkDrop (`.milk`)** — Direct HLSL & NS-EEL2 AST → WGSL compilation with GPU compute per-frame/per-vertex warp fields, custom shapes & waves, motion vectors, cascading blur ladder, and `megabuf`/`gmegabuf` persistence (**9,700+** verified presets).
- **ShaderToy (`.glsl`, `.json`, `.zip`)** — Full multipass support (`Common`, linear float `Buffer A..D`, `Image`), cubemaps, 3D volume textures, audio spectrum/waveform channels, `iFrame` binding, and `sampler2D` helper specialization (**321/321** corpus verified).
- **ISF 2.0 (`.fs`)** — Single- and multi-pass `PASSES` pipeline with `PASSINDEX`, `FRAMEINDEX`, `FLOAT` persistent ping-pong targets, custom pass `WIDTH`/`HEIGHT` expressions, `IMG_PIXEL`/`IMG_SIZE`/`IMG_THIS_NORM_PIXEL`, and automatic uniform animation (**363/363** corpus verified).
- **Native WGSL (`.wgsl`) & Built-ins** — Direct WGSL presets, built-in Equaliser Bars & Spectrogram, 8-mode crossfade transitions, beat-triggered Hard Cuts / Glitch Cuts, and dev-mode hot reload.

### Modern & Retro Audio Pipeline
- **Modern Formats** — MP3, FLAC, WAV, OGG, M4A, MP4, and AAC via `symphonia` with seeking and `.m3u` / folder playlist queues.
- **Amiga & PC Tracker Modules** — MOD, XM, S3M, and IT via `xmrs`/`xmrsplayer` with seeking.
- **Commodore 64 SID** — PSID/RSID playback via `sidera` 6502 emulation with HVSC `Songlengths.md5`/`Songlengths.txt` duration lookup.
- **Live Capture** — System-wide loopback audio capture (Spotify, YouTube, DAWs, games) and live microphone input.
- **Real-Time Analysis** — 4096-pt stereo FFT, perceptual bass/mid/treble bands, beat detection, and live sensitivity adjustment (`f`).

---

## Quick Start

### 1. Clone the Preset Pack
```bash
git clone https://github.com/p-viz/p-viz-preset-pack
```

### 2. Run the Desktop GUI (`g-viz`)
```bash
git clone https://github.com/p-viz/g-viz
cd g-viz
cargo run --release -- --media ~/music/track.mp3 --presets ../p-viz-preset-pack
```

### 3. Run the Terminal Visualizer (`t-viz`)
```bash
git clone https://github.com/p-viz/t-viz
cd t-viz
cargo run --release -- --media ~/music/track.mp3 --preset ../p-viz-preset-pack
# Or launch in Amiga demoscene retro mode:
cargo run --release -- --media ~/music/track.mp3 --preset ../p-viz-preset-pack --retro
```

### 4. Use `l-viz` in Your Own Rust Project
```toml
[dependencies]
l-viz = "0.8.5"
```
See [`l-viz/README.md`](https://github.com/p-viz/l-viz#readme) and [`RENDER-CONTRACT.md`](https://github.com/p-viz/l-viz/blob/main/docs/RENDER-CONTRACT.md) for API usage and the WebGPU binding contract.

---

## Shared Controls

`t-viz` and `g-viz` share the same keyboard layout (lowercase = audio/UI/quit, uppercase = presets):

| Key | Action |
|---|---|
| `Space` / `p` | Play / Pause |
| `b` / `n` | Previous / Next track |
| `[` / `]` | Seek backward / forward 5s (non-SID formats) |
| `-` / `=` (`+`) | Volume down / up (5% step) |
| `m` | Mute / Unmute |
| `f` | Cycle live FFT sensitivity (`Very Low` / `Low` / `Default` / `High`) |
| `r` / `s` | Audio repeat / Audio shuffle |
| `{` / `}` | Previous / Next preset |
| `R` / `S` | Preset lock (auto-advance) / Preset shuffle |
| `i` | Toggle info bar (`t-viz`) / Cycle UI panels (`g-viz`) |
| `h` / `?` | Toggle controls help overlay (`t-viz`) |
| `F` / `F11` | Toggle fullscreen (`g-viz`) |
| `q` / `Ctrl+C` | Quit |

---

## Platform Support

| Platform | GPU Backends | Audio | Notes |
|---|---|---|---|
| **Linux** | Vulkan, OpenGL/GLES | ALSA / PipeWire / PulseAudio (files, loopback, mic) | Native X11 & Wayland |
| **Windows** | DirectX 12, Vulkan | WASAPI (files, system loopback, mic) | `g-viz` release builds launch directly with no console window and embedded `.exe` icon |
| **macOS** | Metal | CoreAudio (files, mic) | Supported via `wgpu` + SDL3 |
| **WSL3 / WSLg** | OpenGL/GLES (`GALLIUM_DRIVER=d3d12`) | WSLg PulseAudio bridge (files, mic) | See the WSL3 setup notes in [`t-viz`](https://github.com/p-viz/t-viz#wsl3--wslg-support) and [`g-viz`](https://github.com/p-viz/g-viz#wsl3--wslg-support) |

---

## Acknowledgments & References

The `p-viz` ecosystem builds upon and draws reference from the demoscene and open-source visualizer community:

- [**projectM**](https://github.com/projectM-visualizer/projectm) & [**projectm-eval**](https://github.com/projectM-visualizer/projectm-eval) — MilkDrop rendering and NS-EEL2 evaluation reference
- [**Unknown Worlds `hlslparser`**](https://github.com/unknownworlds/hlslparser) & [**MilkDrop3**](https://github.com/milkdrop2077/MilkDrop3) — HLSL grammar and preset visual parity reference
- [**`sidera`**](https://crates.io/crates/sidera) & [**`xmrs` / `xmrsplayer`**](https://crates.io/crates/xmrs) — Pure-Rust C64 SID and tracker module playback
- [**`wgpu` / `naga`**](https://github.com/gfx-rs/wgpu), [**`symphonia`**](https://github.com/pdeljanov/Symphonia), [**`sdl3`**](https://crates.io/crates/sdl3), and [**Dear ImGui**](https://github.com/ocornut/imgui)

---

## License

All `p-viz` repositories (`l-viz`, `t-viz`, and `g-viz`) are licensed under the **MIT License**.

Community shader presets in [`p-viz-preset-pack`](https://github.com/p-viz/p-viz-preset-pack) are distributed unmodified under their original authors' license terms.

## Warning

**Photosensitive Seizure Warning:** `t-viz` and `g-viz` render rapidly flashing and high-contrast visual effects that may trigger seizures in individuals with photosensitive epilepsy. Use at your own risk.
# .github
