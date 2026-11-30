# Product requirements

## P0: useful protection during active use
- Per-monitor opt-in, OLED identification with manual override, no assumption that EDID reliably identifies OLED.
- Observe-only mode, live heatmap and actual dimming-mask preview; explicit opt-in to applying dimming.
- Detect persistent regions independently of global keyboard/mouse activity. Scrolling a chat must not reset the sidebar; moving content must recover promptly.
- Smooth spatial and temporal dimming, configurable maximum, delay, fade and recovery; avoid harsh rectangular boundaries and flickering.
- HDR-aware behavior from the first hardware prototype; never silently treat HDR as SDR.
- Tray status, global emergency pause hotkey, per-display pause, clear status when capture or rendering is unavailable.
- No modification of original application windows, color profiles, vendor services, panel firmware or registry to achieve regional dimming.

## P1: controls and UX
Dashboard: display selector, protection status, capture coverage, HDR/SDR, adapter, current sample rate, active dimming percentage, exposure statistics, estimated saved exposure and resource use.
Heatmaps: live luminance, static age, recent exposure, lifetime estimated exposure, applied dimming and estimated avoided exposure; channel selectors and legend; hover/zoom/pan and export. No screenshots behind maps by default. See heatmap specification.
Settings: per-display profiles, sensitivity, sampling, mask resolution, fade speed, maximum dimming, cursor vicinity recovery, AC/DC policy, idle dim/blank timers, per-app exclusions, fullscreen policy, startup, retention, reset/export history.
Profiles: conservative desktop, aggressive desktop, media/game, observe-only; configurable and not claims of optimal panel protection.
Tray: status, pause for duration/until restart, open dashboard, exit. Pause must have unambiguous status.
UI should be compact, dark by default, accessible, and avoid itself introducing excessive bright static UI. No web account or compulsory telemetry.

## P2: research-dependent features
Whole-image pixel shifting (not moving individual windows), dynamic brightness policy, optional taskbar/static UI assistance, supported monitor maintenance reminders and read-only panel capability reporting. Do not trigger undocumented refresh cycles or interfere with OEM maintenance. Pixel shift must preserve input alignment, avoid cropping surprises and be disabled if unavailable.
Potential future cross-platform ports; Windows 11 first.

## Non-goals
Repairing existing burn-in, measuring actual subpixel degradation without calibration, guaranteeing lifespan, recording screen contents, replacing firmware compensation, forcing overlays into protected content, or bypassing game anti-cheat.

All numerical defaults in architecture are provisional engineering starting points, not manufacturer recommendations.
