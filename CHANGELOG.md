# Changelog

All notable changes are documented here.

---

## [2.0.0] — 2026-03-24

### Physics — Four calibration improvements

**Problem identified:** The v1.0 linear-elastic model (E_r = 100 GPa, no porous zone) predicted crack onset at slider position ~0.011% — essentially any non-zero corrosion. At 1% corrosion the computed hoop stress ratio was σ/f_ct = 97, which is physically impossible in a linear-elastic framework. The concrete would have fractured, redistributed stresses, and partially collapsed long before that ratio.

**Root causes:**
1. Rust modulus E_r = 100 GPa represents crystalline iron — the amorphous rust that forms in the annular gap is 5–20 GPa
2. No porous zone: the ITZ void around the rebar absorbs initial rust products before pressure builds
3. No post-crack stress bound: the elastic model grows stress without limit beyond f_ct

### Changes

#### Fix 1 — Porous zone / ITZ free-expansion threshold
- Added `δ₀ = 0.010 + 0.040 × max(0, 50 − f_c) / 30` mm (Liu & Weyers 1998)
- Effective expansion: `Δu_eff = max(0, Δu − δ₀)`
- Shifts crack onset from ~0.01% to empirically correct ~0.3%

#### Fix 2 — Calibrated rust modulus
- Changed `E_r` from 100,000 MPa (100 GPa) to **10,000 MPa (10 GPa)**
- Reflects amorphous, porous rust products rather than solid crystalline iron

#### Fix 3 — Bhargava (2006) crack width model
- Replaced arbitrary visual scaling with calibrated empirical formula:
  `W_s = 0.0575 × (x_corr − x_cr)^0.6` [mm]
- Added "Crack onset x_cr" readout showing critical corrosion depth
- Added "Surface crack W_s" readout showing calibrated width in mm
- Crack line width and length on canvas now driven by W_s

#### Fix 4 — Hillerborg tension-softening
- Added `σ_soft = f_ct × exp(−W_s / W_c)`, W_c = 0.30 mm
- Prevents unphysical stress runaway past f_ct
- Applied as `softFac` to stress heatmap: heatmap correctly cools as cracks open
- "Hoop stress" readout now shows σ_soft (not raw elastic σ)

### Phase trigger updates
- Phase 3 ("Pressure builds"): changed from `corr > 15%` to `Δu_eff > 0` (ITZ void filled)
- Phase 4 ("Micro-cracks"): changed from `σ/f_ct > 0.5` to `W_s > 0` (Bhargava nucleation)
- Phase 5 ("Visible cracks"): changed from `σ/f_ct > 1.0` to `W_s ≥ 0.05 mm` (feeler gauge)

### Status display updates
- MICRO-CRACKING: `W_s > 0`
- CRACKED: `W_s > 0.05 mm`
- WIDE CRACKS: `W_s > 0.30 mm`
- (Previously all crack states were triggered by uncapped elastic stress ratio)

### Behaviour comparison (C30, Ø16, 40 mm cover)

| Corr % | v1.0 status | v2.0 status | v2.0 W_s |
|---|---|---|---|
| 0% | INTACT | INTACT | 0 |
| 1% | CRACKED (ratio 97×) | MICRO-CRACKING | 0.008 mm |
| 16% | CRACKED (ratio 550×) | MICRO-CRACKING | 0.050 mm |
| 30% | CRACKED (ratio 1100×) | CRACKED | 0.073 mm |
| 60% | SPALLING | SPALLING | 0.111 mm |

---

## [1.0.0] — 2026-03-24

### Initial release

- Single-file interactive HTML simulator (no dependencies)
- Lamé thick-walled cylinder model for interface pressure
- Eurocode f_ct = 0.3 f_c^(2/3) tensile strength
- 4 sliders: corrosion level, rebar diameter, cover depth, concrete grade
- 7-phase badge strip with live readouts
- Canvas layers: concrete texture, stress heatmap, rust rings, steel rebar, crack lines, spalling, water particles
- Blueprint dark theme (IBM Plex Sans/Mono, #0d1b2a background)
