# atlas-075-kdr

**Pulse shutter** · Program stutters and gates on an effects grid.

![Atlas 075 Pulse shutter CLAP editor with Stutter, Ring, Cut and Blend controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [klknn/kdr](https://github.com/klknn/kdr) (BSL-1.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — D-language Dplug suite (incl. `synth2`, stutter, color-bass tools)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-075-kdr/releases) page:

- **Linux (`x86_64`)**: `atlas-075-kdr-linux-x86_64.clap.tar.gz` — extract `atlas-075-kdr.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-075-kdr-macos-arm64.clap.tar.gz` — extract `atlas-075-kdr.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=75 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_075_kdr.so` to `atlas-075-kdr.clap`.
On macOS, package `target/release/libatlas_075_kdr.dylib` into `atlas-075-kdr.clap/Contents/MacOS/atlas-075-kdr`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
