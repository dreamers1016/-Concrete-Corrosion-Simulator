# Physics Reference

Detailed derivations and calibration notes for every model used in the simulator.

---

## 1. Corrosion Depth → Rust Expansion

The slider maps "corrosion level" to a physical corrosion penetration depth:

```
x_corr = (level / 100) × 5 mm
```

This represents 0–5 mm of steel radius consumed — from surface oxidation at 0% to near-full radius loss at 100%.

The rust product (primarily Fe(OH)₃ / goethite) occupies a larger volume than the parent iron. The radial displacement exerted at the steel–concrete interface is:

```
Δu = x_corr × (α − 1)

α = V_rust / V_steel ≈ 3.5  (mid-range; literature range: 2.0–6.5 depending on oxide species)
```

For α = 3.5:  every 1 mm of steel consumed produces 2.5 mm of outward radial expansion.

**Note on α:** The exact value depends on the dominant corrosion product:

| Product | Formula | α |
|---|---|---|
| FeO (wustite) | FeO | ~1.7 |
| Fe₃O₄ (magnetite) | Fe₃O₄ | ~2.0 |
| Fe₂O₃ (haematite) | Fe₂O₃ | ~2.2 |
| Fe(OH)₂ | — | ~3.0 |
| Fe(OH)₃ (goethite) | — | ~3.5–4.2 |
| FeOOH + H₂O | — | ~4.0–6.5 |

Chloride-driven corrosion typically produces a mix; α = 3.5 is the standard conservative mid-estimate.

---

## 2. Porous Zone / ITZ Free-Expansion Threshold

**Source:** Liu & Weyers (1998), *ACI Materials Journal 95(6)*

In practice, the very first rust products diffuse into the porous interfacial transition zone (ITZ) that surrounds every rebar. This zone contains microvoids, bleed-water channels, and crystal growth defects. No radial pressure is generated until these voids are filled.

```
Δu_eff = max(0,  Δu − δ₀)

δ₀ = 0.010 + 0.040 × max(0, 50 − f_c) / 30   [mm]
```

| Grade | δ₀ |
|---|---|
| C20 | 0.050 mm |
| C30 | 0.037 mm |
| C40 | 0.023 mm |
| C50 | 0.010 mm |

Higher-grade concrete has a lower w/c ratio, denser microstructure, and a thinner ITZ — so pressure builds sooner. Without this correction, the naive model predicts cracking at x_corr ≈ 0.5 μm (basically zero corrosion), which is ~20–100× earlier than empirical observation.

---

## 3. Lamé Thick-Walled Cylinder Model

**Source:** Timoshenko & Goodier (1970), *Theory of Elasticity*, §125

The concrete annulus surrounding each rebar is modelled as a thick-walled cylinder:
- Inner radius: `a` (rebar surface, mm)
- Outer radius: `b = a + cover` (mm)
- Internal pressure: `p` (MPa) from rust expansion
- External pressure: 0 (free surface)

The radial displacement at the inner face `r = a` due to internal pressure `p` is:

```
u_a = (p × a / E_c) × [(1−ν_c)a² + (1+ν_c)b²] / (b²−a²)

    ≡  (p × a / E_c) × [(b²+a²)/(b²−a²) + ν_c]   [algebraic identity]
```

The rust layer simultaneously compresses under the same pressure `p`. Treating the rust shell as a thin elastic ring:

```
u_rust = p × a / E_r
```

Total compatibility condition — the sum of displacements equals the effective expansion:

```
u_rust + u_a = Δu_eff

p × a × [1/E_r  +  (1/E_c) × ((b²+a²)/(b²−a²) + ν_c)]  =  Δu_eff
```

Solving for p:

```
compliance = a × [1/E_r  +  (1/E_c) × ((b²+a²)/(b²−a²) + ν_c)]

p = Δu_eff / compliance   [MPa]
```

**Parameters:**

| Symbol | Value | Source |
|---|---|---|
| E_c | 4700 √f_c MPa | ACI 318-19 §19.2.2 |
| E_r | 10,000 MPa (10 GPa) | Calibrated for amorphous rust |
| ν_c | 0.2 | Standard for normal-weight concrete |

**On E_r:** Published values span 40–160 GPa for crystalline iron oxides, but the rust that forms in the annular gap is amorphous and porous, with a practical modulus of **5–20 GPa**. Using 100 GPa (crystalline) over-predicts interface pressure by ~10× at low corrosion levels. The simulator uses 10 GPa as a calibrated mid-estimate.

---

## 4. Hoop (Circumferential) Stress Distribution

```
σ_θ(r) = p · a² · (b² + r²) / (r² · (b² − a²))
```

Properties:
- **Maximum at r = a** (inner concrete face):  `σ_θ_max = p · (b²+a²)/(b²−a²)`
- **Minimum at r = b** (outer cover face):  `σ_θ_min = p · 2a²/(b²−a²)`
- Ratio max/min = `(b²+a²) / (2a²)` — always > 1; cracking initiates at the rebar surface

The heatmap renders this distribution radially for each rebar, modulated by the Hillerborg softening factor (see §7).

---

## 5. Concrete Tensile Strength

**Source:** EN 1992-1-1:2004 (Eurocode 2), Table 3.1

```
f_ct = 0.3 × f_c^(2/3)   [MPa,  f_c in MPa]
```

| Grade | f_c (MPa) | f_ct (MPa) |
|---|---|---|
| C20 | 20 | 2.21 |
| C25 | 25 | 2.57 |
| C30 | 30 | 2.90 |
| C35 | 35 | 3.21 |
| C40 | 40 | 3.51 |
| C45 | 45 | 3.80 |
| C50 | 50 | 4.07 |

---

## 6. Critical Corrosion Depth at Crack Initiation

Cracking begins when `σ_θ(a) = f_ct`. Solving for the corresponding critical interface pressure:

```
p_crit = f_ct × (b² − a²) / (b² + a²)
```

Back-solving through the Lamé compliance:

```
Δu_eff_crit = p_crit × compliance

x_cr = (Δu_eff_crit + δ₀) / (α − 1)   [mm]
```

This is the threshold shown in the "Crack onset x_cr" readout. It depends on all four slider parameters simultaneously — increasing cover depth or concrete grade raises x_cr (more corrosion is needed before cracking).

**Example (C30, Ø16, 40 mm cover):**

```
a = 8 mm,  b = 48 mm,  f_ct = 2.90 MPa,  E_c = 25,743 MPa
compliance = 1.191 × 10⁻³ mm/MPa
p_crit = 2.743 MPa
x_cr = 0.016 mm  (16 μm)
```

Empirical range from lab data: 10–100 μm — the model sits in the correct zone.

---

## 7. Bhargava Crack Width Model

**Source:** Bhargava, K. et al. (2006), *Nuclear Engineering and Design 236(11)*

An empirically calibrated power-law relating surface crack width to excess corrosion depth beyond the crack initiation threshold:

```
W_s = 0.0575 × (x_corr − x_cr)^0.6   [mm,  x_corr in mm]
```

Calibrated against accelerated-corrosion pull-out and beam specimens with varying:
- Cover-to-diameter ratios (c/d = 1.0–3.5)
- Bar diameters (Ø10–Ø32)
- Concrete grades (C20–C40)

**Crack width categories (engineering thresholds):**

| W_s | Classification |
|---|---|
| 0 | No crack |
| < 0.01 mm | Invisible micro-crack |
| 0.01–0.05 mm | Micro-crack (dye penetrant / microscope) |
| 0.05–0.15 mm | Fine crack (feeler gauge) |
| 0.15–0.30 mm | Visible crack (naked eye) |
| > 0.30 mm | Wide crack (durability concern, ACI/Eurocode limit) |

**Predicted W_s at default parameters (C30, Ø16, 40 mm cover):**

| Slider | x_corr | W_s | Classification |
|---|---|---|---|
| 1% | 0.050 mm | 0.008 mm | Micro-crack |
| 16% | 0.800 mm | 0.050 mm | Fine crack onset |
| 30% | 1.500 mm | 0.073 mm | Fine crack |
| 60% | 3.000 mm | 0.111 mm | Visible crack |
| 100% | 5.000 mm | 0.151 mm | Visible crack |

---

## 8. Hillerborg Tension-Softening

**Source:** Hillerborg, Modéer & Petersson (1976), *Cement and Concrete Research 6(6)*

The linear-elastic Lamé model predicts hoop stresses that continue growing indefinitely beyond f_ct — physically impossible, since cracked concrete cannot carry tension. The Hillerborg cohesive crack model represents the fracture process zone (FPZ) ahead of a crack tip: concrete softens but does not snap instantly to zero stress.

```
σ_soft = f_ct × exp(−W_s / W_c)

W_c = 0.30 mm   (critical crack width — concrete fully softened)
```

This exponential softening curve has three important properties:

1. **At W_s = 0** (crack initiation): `σ_soft = f_ct` — stress equals tensile strength ✓
2. **At W_s = W_c** (= 0.30 mm): `σ_soft = f_ct / e ≈ 0.37 f_ct` — significant loss of capacity
3. **As W_s → ∞**: `σ_soft → 0` — fully open crack, no tension transferred

The softening factor is applied to the elastic Lamé stress field to produce the displayed hoop stress and the heatmap:

```
softFac = σ_soft / σ_elastic   (0 < softFac ≤ 1)
σ_display(r) = σ_θ(r) × softFac
```

This makes the heatmap intuitively correct: it brightens red as stress builds toward f_ct, peaks at crack onset, then cools back toward blue as cracks open and stress redistributes — matching real structural behaviour.

---

## Model Limitations

| Limitation | Effect | Recommended improvement |
|---|---|---|
| Uniform corrosion assumed | Real chloride attack is localised (pitting) | Asymmetric half-annulus rust geometry |
| Single rebar analysed | Adjacent rebars' stress fields interact | Superposition of Lamé fields |
| Plane stress (2D) | Ignores longitudinal stress and end effects | 3D FEM for research use |
| Linear E_c post-crack | Concrete modulus degrades with damage | Concrete damage plasticity (CDP) model |
| Static W_c = 0.30 mm | W_c varies with aggregate size and mix | W_c = G_f / (0.75 f_ct), G_f from mix |
| No time axis | Slider is abstract "level %" | Faraday's law: x_corr(t) from i_corr |
