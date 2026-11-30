# Roadmap and acceptance gates

All work is planned, not implemented. Prioritize a usable heatmap and active-use dimming over feature count.

## M0: environment and synthetic engine
- [ ] Install/verify Visual Studio Build Tools with Desktop C++, Windows SDK, CMake, .NET SDK; pin reproducible versions.
- [ ] Scaffold native engine, shader compilation, C# UI, test runner and Windows CI.
- [ ] Implement deterministic CPU reference model and synthetic frame generator; verify static detection, time integration, channel handling, mask smoothing, resets, missing frames.
- [ ] Document configuration/schema, logging and failure states.

## M1: observe-only capture and heatmap
- [ ] Enumerate displays, select OLED manually, capture one monitor without applying overlay.
- [ ] Validate HDR/SDR conversion and adapter usage on AORUS MASTER 16.
- [ ] GPU tile analysis and real-time dashboard heatmaps (luminance, static age, recent and cumulative exposure).
- [ ] Durable per-panel history, coverage, export PNG, restart recovery.
- [ ] Acceptance: static sidebar remains highlighted during scrolling; no stored screenshots, correct suspend and display mapping, useful live metrics.

## M2: active localized dimming
- [ ] DirectComposition overlay, click-through, no activation, emergency pause.
- [ ] Prove capture feedback avoidance and attenuation under SDR/HDR.
- [ ] Implement configurable conservative policy, feathered masks, smooth recovery, applied/avoided maps.
- [ ] Test cursor, drag, keyboard, notifications, accessibility, screenshots, screen sharing, video and fullscreen; pause in unsupported contexts.
- [ ] Acceptance: no runaway dimming, no stuck overlay, no input interference, measurable attenuation, clear status; explicit enable after observe-only onboarding.

## M3: reliable daily driver
- [ ] Multi-display, HDR toggling, mixed DPI, rotation, hotplug, lock/unlock, sleep/resume, battery, device loss.
- [ ] Tray, startup opt-in, presets, exclusions, diagnostics, update/config migration, uninstall cleanup.
- [ ] Benchmark CPU/GPU/memory/power/frame times against baseline on AC/DC; check dGPU wake. Test long-running soak and crash recovery.
- [ ] Package non-admin app, document limitations, privacy and recovery instructions.

## M4: advanced protection research
- [ ] Whole-display pixel shift feasibility with correct input alignment.
- [ ] Idle protection, optional taskbar controls, brightness policy, documented OEM maintenance integration only.
- [ ] Improve heatmap resolution and exposure calibration with evidence; historical comparisons and time windows.
- [ ] Evaluate additional panel types and hardware; public beta only after compatibility and safety tests.

## Test matrix
Synthetic black/white/color patches; fixed thin text; blinking cursor; scrolling center/static sidebar; scene cuts; video; HDR highlights and SDR white; overlay exclusion on/off; screenshot and screen sharing; monitor disconnect/reconnect; identical monitor models; scaling/rotation; window spanning displays; exclusive/borderless games; lock/UAC/DRM; sleep and restart; corrupt checkpoint; engine/UI crash; stale frames. No stress testing by intentionally leaving bright patterns on OLED for extended durations. Prefer brief tests and synthetic replay. Measure with an external meter if available, otherwise report software estimates.

## Release criteria
No undocumented hardware writes, no raw screenshots at rest, no silent unsupported status, reversible settings, emergency pause, tests passing, explicit known limitations, measured resource costs. Do not promise burn-in prevention or panel lifespan.
