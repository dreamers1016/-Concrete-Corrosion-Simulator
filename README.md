# Concrete Corrosion Simulator

An interactive, physics-based educational simulator showing how rebar corrosion destroys reinforced concrete from the inside out.

**[Open `concrete-corrosion-simulator.html` in any browser — no install, no dependencies.]**

![Simulator screenshot showing a concrete cross-section with three rebars, rust rings, stress heatmap, and cracking](docs/screenshot-placeholder.png)

---

## What It Simulates

Reinforced concrete fails when embedded steel rusts. The rust product (Fe(OH)₃) occupies **~3.5× the volume** of the original iron. That expansion cannot be accommodated by the surrounding concrete, so it builds radial pressure — eventually splitting the cover in tension. This process is responsible for the majority of deterioration in bridges, marine structures, and parking garages worldwide.

The simulator lets you watch this mechanism unfold in real time across four engineering stages:

| Stage | What is happening |
|---|---|
| 0 → 0.32% | Water permeates pores; rust forms but fills the interfacial transition zone void |
| 0.32% → ~16% | Effective pressure builds; micro-cracks nucleate at the rebar surface |
| ~16% → 60% | Cracks reach the concrete surface and widen; bond is progressively lost |
| 60% → 100% | Cover spalls; cascade structural failure |

---

## Physics Model

Four calibrated models are layered together. See [`PHYSICS.md`](PHYSICS.md) for full derivations.

### 1 — Rust Expansion (volumetric)

```
Δu  = x_corr × (α − 1)
α   = 3.5   (Fe → Fe(OH)₃, mid-range of published 2.0–6.5)
```

`x_corr` is the corrosion penetration depth (mm), driven by the slider (0–5 mm over 0–100%).

### 2 — Porous Zone / ITZ Free-Expansion Threshold *(Liu & Weyers 1998)*

```
Δu_eff = max(0,  Δu − δ₀)
δ₀ = 0.010 + 0.040 × max(0, 50 − f_c) / 30   [mm]
```

Rust products first fill the interfacial transition zone (ITZ) void `δ₀` before exerting any pressure. Lower-grade concrete (higher w/c ratio) has a larger ITZ void. This single correction shifts crack onset from the unphysical `~0.01%` of a naive model to the empirically observed `~0.3%`.

### 3 — Lamé Thick-Walled Cylinder Pressure *(Timoshenko)*

```
compliance = a × [ 1/E_r  +  (1/E_c) × ((b²+a²)/(b²−a²) + ν_c) ]

p  = Δu_eff / compliance
```

- `a` = rebar radius (mm)
- `b` = a + cover depth (mm)
- `E_r` = **10 GPa** (amorphous rust — calibrated, not crystalline 100 GPa)
- `E_c` = 4700 √f_c MPa (ACI 318)
- `ν_c` = 0.2

### 4 — Hoop Stress Distribution *(Lamé)*

```
σ_θ(r) = p · a² · (b² + r²) / (r² · (b² − a²))
```

Maximum at r = a (inner concrete face). Used for the radial stress heatmap.

### 5 — Concrete Tensile Strength *(Eurocode 2)*

```
f_ct = 0.3 × f_c^(2/3)   [MPa,  f_c in MPa]
```

### 6 — Critical Corrosion Depth at Crack Initiation

```
p_crit  = f_ct × (b² − a²) / (b² + a²)
x_cr    = (p_crit × compliance + δ₀) / (α − 1)
```

Shown live in the "Crack onset x_cr" readout.

### 7 — Bhargava et al. (2006) Crack Width Model

```
W_s = 0.0575 × (x_corr − x_cr)^0.6   [mm]
```

Empirically calibrated against accelerated-corrosion lab data. Drives all crack visuals and phase triggers. At default parameters (C30, Ø16, 40 mm cover):

| Slider | x_corr | W_s |
|---|---|---|
| 1% | 0.050 mm | 0.008 mm (micro) |
| 16% | 0.800 mm | 0.050 mm (feeler gauge) |
| 30% | 1.500 mm | 0.073 mm (visible) |
| 60% | 3.000 mm | 0.111 mm (wide) |

### 8 — Hillerborg Tension-Softening *(post-crack stress relaxation)*

```
σ_soft = f_ct × exp(−W_s / W_c)   [W_c = 0.30 mm]
```

Once cracks open, hoop stress relaxes exponentially as the fracture process zone widens. This prevents the unphysical stress runaway (`σ >> f_ct`) of a purely linear-elastic model. The heatmap display uses `σ_soft`, which correctly dims back toward zero as cracks fully open.

---

## Controls

| Slider | Range | Default | Physical effect |
|---|---|---|---|
| Corrosion Level | 0–100% | 0% | Maps to x_corr = 0–5 mm depth |
| Rebar Diameter | 8–32 mm | 16 mm | Sets radius `a`; affects compliance and hoop stress |
| Cover Depth | 20–75 mm | 40 mm | Sets `b = a + cover`; larger cover → higher crack threshold |
| Concrete Grade | C20–C50 | C30 | Sets f_c, E_c, f_ct, and ITZ porous zone δ₀ |

## Live Readouts

| Readout | Description |
|---|---|
| Rust expansion Δu | Total radial rust expansion (mm) |
| Internal pressure | Lamé interface pressure (MPa) |
| Hoop stress σ_soft | Hillerborg-softened hoop stress at r = a (MPa) |
| Tensile strength f_ct | Eurocode concrete tensile capacity (MPa) |
| Stress ratio σ/f_ct | Normalised damage indicator |
| Crack onset x_cr | Corrosion depth at first crack (mm) |
| Surface crack W_s | Bhargava calibrated crack width (mm) |

---

## 7-Phase Badge Strip

| # | Label | Trigger |
|---|---|---|
| 1 | Water seeps in | corr > 0% |
| 2 | Rust forming | corr > 5% |
| 3 | Pressure builds | Δu_eff > 0 (ITZ void filled) |
| 4 | Micro-cracks | W_s > 0 mm |
| 5 | Visible cracks | W_s ≥ 0.05 mm |
| 6 | Spalling | corr > 60% |
| 7 | Cascade failure | corr > 85% |

---

## Canvas Rendering Layers

Drawn bottom-up each frame:

1. **Concrete body** — gray fill with procedural aggregate texture (seeded PRNG)
2. **Stress heatmap** — radial gradient per rebar, `hsl(220→60→0)` blue→yellow→red, scaled to `σ_soft/f_ct`
3. **Rust rings** — orange-brown radial gradient + texture spots, thickness ∝ `Δu`
4. **Steel rebar cores** — radial gradient with deformed-bar ribs and specular highlight
5. **Crack lines** — jagged paths (seeded PRNG), width ∝ `W_s` (Bhargava)
6. **Spalling chunks** — displaced irregular polygons, onset at 60%
7. **Water particles** — animated droplets with crack-seeking gravity when cracked
8. **Cascade failure overlay** — red wash + spanning cracks at 85%+

---

## Technical Stack

- Single HTML file, zero dependencies, zero build step
- Vanilla JavaScript (ES6+), Canvas 2D API
- Google Fonts CDN: IBM Plex Sans + IBM Plex Mono
- `requestAnimationFrame` loop at native display refresh rate
- Seeded PRNG (LCG) for deterministic crack and texture geometry

---

## References

| Source | Used for |
|---|---|
| Liu, Y. & Weyers, R.E. (1998). *Modelling the time-to-corrosion cracking in chloride contaminated reinforced concrete structures*. ACI Materials Journal, 95(6). | Porous zone model δ₀ |
| Bhargava, K. et al. (2006). *Analytical model for time to cover cracking in RC structures due to rebar corrosion*. Nuclear Engineering and Design, 236(11). | Crack width model W_s |
| Hillerborg, A., Modéer, M. & Petersson, P.E. (1976). *Analysis of crack formation and crack growth in concrete by means of fracture mechanics and finite elements*. Cement and Concrete Research, 6(6). | Tension-softening W_c |
| Timoshenko, S.P. & Goodier, J.N. (1970). *Theory of Elasticity* (3rd ed.). McGraw-Hill. | Lamé thick-walled cylinder |
| ACI 318-19. *Building Code Requirements for Structural Concrete*. American Concrete Institute. | E_c = 4700√f_c |
| EN 1992-1-1:2004. *Eurocode 2: Design of concrete structures*. CEN. | f_ct = 0.3 f_c^(2/3) |

---

## License

MIT — free to use, adapt, and redistribute with attribution.
