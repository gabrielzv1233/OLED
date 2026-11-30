# Engine architecture

## Proposed stack
Native C++20 core, C++/WinRT, Windows Graphics Capture (WGC), Direct3D 11 and HLSL compute, DirectComposition for transparent overlays. C#/.NET settings UI communicates over a versioned, current-user-only named pipe. Keep UI restart independent of core; engine runs as the interactive user, not SYSTEM. CMake/MSVC for native builds and dotnet for UI; reconsider stack after feasibility prototype.

## Pipeline
1. Display manager: enumerate active paths via QueryDisplayConfig/DXGI, adapter LUID, target ID, physical bounds, DPI, rotation, mode, HDR status, EDID identity where available. Reconcile reconnects and device loss.
2. Capture: one session per selected monitor, GPU-resident frames; use floating point format for HDR where supported. Monotonic timestamps, latest-frame queue bounded to one, no blocking compositor thread.
3. Analysis: downsample with luminance statistics (mean and peak/percentile, avoid losing thin bright text), compare frames in linear light with tolerance; compute static confidence, age, recent and cumulative exposure.
4. Policy: combine static confidence, current luminance, local exposure imbalance, user limits, exclusions and state; produce target dimming mask. Preserve moving/interactive regions. History alone must not permanently dim a region regardless of current content.
5. Rendering: per-monitor click-through/no-activate overlay using premultiplied black alpha and DirectComposition; spatial feathering and temporal smoothing. Verify input pass-through, placement, color/HDR response and capture exclusion empirically.
6. Metrics and persistence: periodic compact GPU readback of derived maps, atomic checkpoints, dashboard snapshots independent of capture rate.

## Capture feedback is a release blocker
Try WDA_EXCLUDEFROMCAPTURE on owned top-level overlay windows and verify WGC behavior on each supported Windows path. Do not assume exclusion works everywhere or that a black replacement region is valid. Compare controlled test content with overlay on/off. If source frames include attenuation, keep original-content and estimated displayed-content models distinct; never simply feed darkened frames into static detection and cause oscillation. If uncontaminated capture or a validated correction is not possible, disable adaptive dimming and report reason. Never bypass protected capture.

## Exposure model
Maintain separate channels: current linear luminance L, static age/confidence S, recent exposure R (time-decayed), lifetime estimated exposure E (non-decaying), applied mask M, estimated avoided exposure A. For valid elapsed dt, integrate E += f(estimated emitted light) * dt, per channel if practical. Initial f(L)=L; optional nonlinear weighting only as an explicitly labeled heuristic. Integrate actual attenuated estimate rather than undimmed input; A integrates the nonnegative difference. Do not pretend RGB framebuffer channels directly correspond to physical WOLED/QD-OLED subpixels. HDR scRGB reference values and SDR white level can inform approximate luminance, but panel brightness, tone mapping, ABL and compensation remain uncertain. Label units as relative exposure-hours unless physically calibrated. Track unknown coverage, never count missing samples as zero wear. Do not integrate across sleep/lock/suspend or stale frames without evidence of display state. Lifetime exposure never decays simply because a pixel rests.

## Static detection and policy
Start with 8-16 physical-pixel tiles, 2-5 samples/sec, adjustable. Use difference thresholds and stable-frame confidence; distinguish small cursor/blinking changes from region movement. Use multiscale statistics to preserve narrow high contrast UI. Reset/decay local static age on meaningful change, not global input. Start with proposed 120s static delay, 30s fade, 25% max opacity, fast recovery (~0.5-2s), all adjustable. Bright static content should be prioritized over already-black regions. Apply bounded risk score from current luminance, age and recent/local relative exposure; smooth mask edges and apply hysteresis. Never increase brightness elsewhere to balance wear. Validate mapping from opacity to actual luminance; it is not necessarily linear in HDR.

## State and lifecycle
States: disabled, observing, protecting, paused, idle, unsupported, recovering/error. On stale capture, topology change, invalid frame, GPU reset, session lock or crash, remove/clear overlays safely and show honest coverage state. Resume only after fresh valid frames and validated geometry; do not flash bright/dark frames. Avoid capture of secure desktop, UAC or DRM; exclusive fullscreen and anti-cheat titles default to pause if overlay compatibility is uncertain. Never inject into games. Support hotplug, lid close, AC/DC, sleep/resume, HDR toggle, DPI changes, rotation, multi-adapter and refresh rate changes. Use independent display histories, no merging identical model units without user confirmation. System idle blanking is a separate opt-in policy; restore only when appropriate.

## Interfaces
Engine commands: enumerate displays, get status/capabilities, get/update validated settings, start/stop observe/protect, pause/resume, get map snapshot, export/reset history (explicit confirmation), diagnostics.
Events: topology, state, metrics, snapshot-ready, warning/error. Version message schema; authenticate current-user pipe and restrict ACL. No remote listener. No captured pixels in logs or IPC by default.
Config versioned JSON; map store versioned binary; separate settings from data. Log bounded rotation, errors and timings only.

## Performance hypotheses
Measure before choosing CPU/GPU path. Keep analysis GPU-resident, cap sampling independently of rendering, avoid waking discrete GPU on hybrid laptops if possible. Initial target at 2560x1600: <2% average CPU, <3% incremental GPU utilization on relevant adapter, <150 MB working set, <1 W incremental idle power where feasible, no measurable frame pacing regression beyond test noise. These are goals, not verified benchmarks. Reduce sample rate or pause if resource pressure is excessive.

## Proposed repository layout
- src/engine: capture, display, analysis, policy, compositor, persistence, IPC
- src/shaders: HLSL
- src/ui: settings, tray, maps
- tests: deterministic synthetic frames, history, integration
- tools: diagnostics and benchmark scripts
- docs: requirements, architecture, heatmap, research
- artifacts: local ignored test outputs, never commit personal capture data
