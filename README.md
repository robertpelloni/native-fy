# Native-fy UI Engine

**Version:** 1.0.0-rc.1

An experimental Rust desktop UI runtime that skips web engines entirely:
layout trees are compiled to a native scene graph rendered with `wgpu`,
laid out with `taffy` (flexbox), and scripted through QuickJS (`rquickjs`),
with a Python IPC bridge (`src/python_bridge.rs`). No Chromium, no WebKit,
no DOM — UI is built from native node primitives driven over an MPSC
`UiCommand` channel.

## What it is

- **wgpu scene graph** (`src/render.rs`, ~43 KB) — hardware-accelerated
  instanced quad rendering, `glyphon` font rendering, `resvg`/`tiny-skia`
  SVG rasterization.
- **Taffy flexbox layout** (`src/layout.rs`) — flexbox layout computed in
  Rust.
- **QuickJS runtime** (`src/runtime.rs`, `src/runtime.js`) — JS host
  communicating via non-blocking channels with the main loop.
- **Telemetry dashboard** — single-page live dashboard with performance
  meters (CPU, FPS, RAM, GPU VRAM), latency diagnostics, and service
  status indicators.
- **Python IPC bridge** — socket server on port 9090 for external
  automation, snapshot capture, dashboard toggling, and shutdown
  (`python/nativefy.py` client).

## Build and run

```bash
cargo build --release
xvfb-run -a cargo run --release   # headless Linux
BENCHMARK_MODE=1 cargo run --release
```

End-to-end tests: `npm install && npm run test:e2e` (see `package.json`).

## Status

Experimental pre-release (1.0.0-rc.1), actively developed through
November 2026 (last commit 2026-11-12). The core runtime — render,
layout, JS host, Python bridge — is real code (~135 KB of Rust in
`src/`). Performance and self-healing claims in the project's own
docs (`PERFORMANCE.md`, `TODO.md`) are self-reported and not
independently verified here. No stable release, no published crates,
no downstream users documented.
