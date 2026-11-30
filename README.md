# OLED

A standalone, local-first OLED protection engine for Windows that reduces avoidable display exposure during **active use**, not just while the computer is idle.

**Status: design and research only. No working protection engine yet.**

The initial target is the AORUS MASTER 16 internal OLED running Windows 11, HDR and hybrid/Optimus graphics, but the design must not depend on Gigabyte hardware or software. The goal is practical, configurable protection for OLED desktop monitors and laptops.

## Goals

- Detect persistent bright UI regions even while the rest of the display changes.
- Track cumulative estimated light exposure in physical display coordinates, with per-channel data where possible.
- Apply smooth, click-through, localized dimming with minimal impact on normal use.
- Render live and historical heatmaps, static-content age and the actual applied protection mask.
- Support multiple displays, HDR/SDR, mixed DPI, refresh rates and changing display topology.
- Remain lightweight, offline, reversible and transparent about failures.
- Preserve existing manufacturer and panel protection features; never claim to repair burn-in or guarantee panel lifespan.

## Documentation

- [Product requirements and UX](docs/requirements.md)
- [Engine architecture and algorithms](docs/architecture.md)
- [Heatmap and persistence specification](docs/heatmap.md)
- [Research, risks and vendor findings](docs/research.md)
- [Implementation roadmap and validation](ROADMAP.md)
- [Development and AI contributor guidance](AGENTS.md)

## Design principles

No required cloud, account, telemetry, AI model, elevated service, kernel driver or proprietary OEM dependency for the MVP. Never record desktop screenshots or typed content to disk by default. Exposure maps are sensitive derived data and stay local.

Proposed stack: C++20, C++/WinRT, Direct3D 11, HLSL and DirectComposition, with a separate C#/.NET settings and diagnostics UI. Validate the capture/composition approach on real Windows hardware before committing to it.

Start with an observe-only prototype and a renderable heatmap, then enable conservative dimming explicitly after testing. A transparent failure is better than an invisible protection failure.

The project name is provisional. No license has been selected yet.
