# Renderable heatmap and exposure history

Heatmaps are a core product feature, not merely a debug visualization. They must be available in observe-only mode and with protection enabled.

## Layers
| Layer | Meaning |
| --- | --- |
| Current luminance | Estimated linear light at latest valid capture |
| Static age | Time a local region has remained sufficiently unchanged |
| Static confidence | Confidence in persistence, independent of global activity |
| Recent exposure | Decaying exposure over a selectable window |
| Cumulative exposure | Non-decaying observed relative exposure since tracking began |
| Applied mask | Actual rendered dimming opacity, not merely requested |
| Avoided exposure | Estimated difference compared with no overlay |
| Coverage | Valid observed time versus unknown/unobserved time |

Expose R/G/B estimates and aggregate luminance where capture provides them. Do not describe them as measured physical subpixel wear. Make relative imbalance view optional, not a substitute for absolute scale.

## Visualization
Display selector, physical orientation, full-map preview, pixel/tile hover with values and coordinates, zoom/pan, fixed vs auto scale, selectable time range where data exists, clear legend/units/scale and tracking start. Colorblind-friendly sequential palette; black/gray for missing data distinct from zero exposure. Static age and mask use separate legends. Optional transparent live overlay preview, short timeout, excluded from analysis where supported; never allow diagnostic visualization to become permanent bright content. No screenshot backdrop by default; optional transient local preview only after explicit opt-in.
Export PNG heatmap with legend, timestamp and units, plus optional CSV or versioned binary data; no raw screenshots. Export is user-triggered. Historical snapshots can be rendered later without access to original desktop content. Explain missing periods and model confidence. Do not claim percentage of panel lifespan remaining.

## Data model
Per-display identity: stable local key from available EDID/connector metadata and user assignment; distinguish identical displays. Store panel coordinate dimensions, tile size, rotation transform, capture color space, model version, observed time, unknown coverage, timestamps. Use physical panel coordinates; window movement must not move history. If panel mode changes, map coordinates only when mapping is validated; otherwise start distinct segment and preserve history. Never assume an external monitor is the same panel because the connector matches.
Live maps in GPU buffers/textures; read back low-resolution snapshots for UI/persistence, not full frames. Initial tile size 8 or 16 physical pixels; test thinner structures and adjustable resolution. Use floating point exposure accumulators with precision strategy (double on CPU checkpoints or segmented totals), bounded recent metrics, and non-decaying lifetime totals.
Store under current user's local app data, schema version, checksums, atomic temp-write/rename, previous good checkpoint, crash recovery, capped snapshot retention. Initial proposals: checkpoint every 60s, optional hourly/daily aggregate snapshots for history with configurable retention and disk budget. Never silently reset on corruption or schema mismatch; report and quarantine. Keep lifetime total separate from time-bucket retention. Reset/export/delete controls require explicit user action.
Privacy: exposure patterns can reveal habitual screen layout. No cloud uploads, no raw frame persistence, no window titles or app activity history by default; treat maps as sensitive. Diagnostics opt-in and sanitized.

## Acceptance
Synthetic sidebar stays bright while center scrolls: static map highlights sidebar only, exposure accumulates in both according to light. After sidebar changes, static age resets but cumulative exposure remains. With dimming enabled, applied map matches independently measured compositor output, avoided exposure grows only when attenuation occurs. PNG and stored snapshot reproduce same legend and geometry; suspend/reconnect and HDR changes do not fabricate coverage.
