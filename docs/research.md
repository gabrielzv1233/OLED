# Research and open questions

## Motivation: GiMATE findings
Local investigation of the AORUS MASTER 16 AI Visual stack found DisplayCareKit.dll, AIVisual.dll and AIVisualPIPESvr.exe. The backend was running, and HKCU Software/AIVisualPIP Shift was 1. The observed profile referenced SDC41AB. Prior decompilation review reported a timed pixel shift call with 180-second interval, 1800-second idle threshold and shiftWindows false, moving desktop icons rather than the active desktop image. StaticCtrl appeared in metadata but had no implemented command handler in the reviewed backend. Taskbar hide, transparency and dark mode use Windows controls. These findings concern only reviewed components, not all GiMATE modules or panel firmware. The missing GiMATE settings page and actual hardware maintenance behavior remain unresolved. Keep proprietary binaries/decompiled sources out of this public repository; independent implementation only. See the separate GiMATE-RE project for investigation context.

## Feasibility spikes
- WGC SDR/HDR pixel formats, scRGB conversion, HDR reference white and SDR white-level APIs; compare known test patches and external meter if available.
- DirectComposition alpha blending on HDR/SDR; measure output luminance vs opacity, color shifts, gradients, latency and overlay exclusion behavior.
- WGC overlay exclusion, cursor capture toggles, secure/protected content, capture permission UX, stale frames; no circumvention.
- GPU adapter selection with Optimus and external monitor; verify cross-adapter copies, dGPU wake, battery impact.
- Physical coordinates across DPI/rotation/resolution/VRR; stable display identity and ambiguous reconnects.
- Whole-screen shift: investigate documented display/driver APIs, GPU transforms and compositor alternatives. An overlay alone cannot shift underlying desktop; a capture/re-display solution introduces latency, input mapping, HDR/DRM and feedback issues. Do not ship unless robust, otherwise explicitly unsupported.
- Monitor maintenance: discover documented vendor APIs and DDC/CI capabilities read-only first. Never issue speculative firmware commands or excessive compensation cycles.
- Compare existing OLED tools and relevant research before asserting novelty; this repository makes no first-ever claim.
- Exposure model validation: distinguish temporary retention, cumulative exposure proxy and actual irreversible degradation. Explore color-specific weighting and temperature/brightness calibration only with defensible evidence.

## Primary API references (starting points; confirm behavior on target)
- https://learn.microsoft.com/windows/uwp/audio-video-camera/screen-capture
- https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity
- https://learn.microsoft.com/windows/win32/directcomp/directcomposition-portal
- https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-querydisplayconfig
- https://learn.microsoft.com/windows/win32/direct3ddxgi/desktop-dup-api

Record OS build, GPU/driver, panel identifier without serial, HDR, power mode, display geometry, test method, expected/observed behavior, logs and evidence grade for each spike. No invented results. Desktop Duplication is a potential fallback, not assumed equivalent to WGC in HDR or exclusion behavior.
