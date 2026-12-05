# CAB – Methods, formulas and worked examples

All values marked [ANNAHME] are tender assumptions to be replaced by project data; [verify] = check against the standard, operator spec or manufacturer data sheet. Every calculation in a board workbook must show **inputs → formula → result → utilisation/margin → source**.

---

## 1. Quantity take-off for duct systems (Kabelschutzrohranlage)

**Inputs:** route length per lot from the longitudinal section (Bau-Stationierung, not corridor axis), trenchless lengths, tie-in/lot-end gaps, number of ducts n, drum length L_d, usable fraction u (0.95–0.98; cut-offs at ends), shafts/handholes, open crossings needing sleeves.

- Billable route L_r = open-cut route + trenchless crossings + tie-in gaps (check what the LV unit "m" means: route-m or duct-m – "abgerechnet je Rohr" means duct-m).
- Duct-m = n × L_r × (1 + snaking 0.5–1.5 %).
- Drums per duct N_d = ceil(L_r × 1.01 / (u × L_d)) – per independent section if sections are physically separated (trenchless pits, shafts).
- Couplers = drum joints (N_d − 1 per duct per continuous section) + 2 per trenchless transition per duct + 2 per shaft per duct (if ducts are cut at shafts) + tie-in gap couplers.
- Sleeves (DN90/110) = open crossings × sleeve length (crossing width + 2 × 1–2 m) × n.
- Shafts / ring pits / joint pits: operator spacing (1.5–3 km typical [verify]) + both sides of trenchless crossings if the operator wants access there + stations + lot ends.
- Test sections: per operator max length (1–2 km for Da50 calliper/air tests [ANNAHME]) – align with shafts and blowing sections.

### Worked example 1 – coupler count vs drum length
Route 25.0 km continuous, 3 × Da50, u = 0.97, snaking 1 %.

| Drum L_d | Drums per duct | Drum-joint couplers (3 ducts) | Total drums |
|---|---|---|---|
| 500 m | ceil(25,250/485) = 53 | 52 × 3 = **156** | 159 |
| 1,000 m | ceil(25,250/970) = 27 | 26 × 3 = **78** | 81 |
| 2,000 m | ceil(25,250/1,940) = 14 | 13 × 3 = **39** | 42 |

Add for e.g. 15 trenchless crossings × 2 transitions × 3 ducts = 90 couplers, and 10 shafts × 2 × 3 = 60 → 1,000 m drums total 228; 2,000 m drums total 189 (−17 %). **Result:** every avoided coupler removes a likely leak point (first-time failures concentrate at couplers) → ask for the longest drums the client stock allows. Margin: none – this is a quantity, check against the LV coupler item (often absent: couplers "im EP").

---

## 2. Pull-in force on PE ducts (bundle pull into casing / small HDD)

- Straight: F = F₀ + μ · w' · g · L (w' = effective weight per m; in a water-filled bore use buoyant weight; in dry casing full weight).
- Bend (capstan): F_out = F_in · e^(μ·θ).
- Permissible: F_perm = σ_perm · A, A = π/4 (d_a² − d_i²); σ_perm for PE 100 short-term at 20 °C ≈ 7.5–10 N/mm² [verify manufacturer, DVGW GW 321 approach; reduce for temperature > 20 °C and pull duration].
- Fill ratio FR = Σ d_a² / D_i² ≤ 0.40 for pulling 3–4 ducts; ≤ 0.53 single [orientation, verify].

### Worked example 2 – 4 × Da50 into DA200 SDR 11 carrier, 400 m
- A (Da50 × 4.6) = π/4 (50² − 40.8²) = **656 mm²**; F_perm at 7.5 N/mm² = **4.9 kN per duct**, 4 ducts = 19.7 kN (assume uneven load share 0.7 → 13.8 kN usable).
- Weight Da50 ≈ 0.66 kg/m [verify] → bundle w = 4 × 0.66 × 9.81 = 25.9 N/m; μ = 0.30 (PE on PE, dry, no lubricant).
- F = 0.30 × 25.9 × 400 = **3.1 kN** (+ entry bend 15°: × e^(0.3×0.26) = 1.08 → 3.4 kN).
- Utilisation 3.4/13.8 = **25 %** → OK. Fill ratio 4 × 50² / 163.6² = **0.37** ≤ 0.40 → OK, leaves no spare unless a 5th duct is dropped.
- If the carrier itself is pulled by HDD: carrier DA200 SDR 11 (A = π/4 (200² − 163.6²) = 10,400 mm²) → F_perm ≈ 78 kN at 7.5 N/mm²; check against rig pull-back, drilling-fluid drag and buoyancy per GW 321.

---

## 3. MV cable pulling and side-wall pressure

- Conductor eye: F_perm = σ · A_cond (Al 30 N/mm², Cu 50 N/mm²); stocking grip: manufacturer value (often lower). Trefoil pre-bundled: 2 cores carry load (conservative).
- SWP = F / R (kN/m) ≤ 3 kN/m single core on rollers [verify manufacturer]; required R ≥ F/SWP_perm; bending radius during pull ≥ 20 D, final ≥ 15 D (single-core XLPE) [verify].
- Jam ratio D_duct,i / d_cable: avoid 2.8–3.2 for 3 single cores pulled in one duct.

### Worked example 3 – trefoil NA2XS2Y 3 × 1 × 240 Al, 18/30 kV
Inputs: w = 3 × 1.9 = 5.7 kg/m [verify data sheet]; rollers μ = 0.15; corner array μ = 0.20; back tension 0.5 kN; route 500 m straight → 90° bend → 200 m straight.
- F₁ = 0.5 + 0.15 × 5.7 × 9.81 × 500/1000 = **4.69 kN**
- F₂ = 4.69 × e^(0.20 × π/2) = **6.43 kN**
- F₃ = 6.43 + 0.15 × 55.9 × 200/1000 = **8.10 kN**
- F_perm (2 cores × 30 × 240) = **14.4 kN** → utilisation 56 % → OK; winch slip clutch ≤ 0.8 × 14.4 = 11.5 kN.
- SWP at bend with R = 1.5 m: 6.43/1.5 = **4.3 kN/m** > 3.0 → NOT OK → R ≥ 6.43/3.0 = **2.14 m** → round trench corner, set R = 2.5 m roller array (SWP 2.6 kN/m, margin 14 %). Alternative: pull from the other end (bend near the winch side raises SWP) – always check both directions.

---

## 4. Duct tests – calibration, air pressure, temperature correction

**Calibration (Kalibrierung):** foam pig (cleaning) then calliper pig/ball of d_cal = k × d_i (k = 0.80–0.85 [verify operator]); Da50 × 4.6 → d_i 40.8 mm → d_cal ≈ 32.6–34.7 mm. Pig must pass every section; stuck pig → locate by pushing rod with metre count → repair pit.

**Air pressure test (Dichtheitsprüfung):** operator-specific. Working values [verify spec / DIN VDE V 0800-740 draft]: PE-HD KSR test pressure 1–6 bar (manufacturer internal 6–9 bar/15 min reported), micro-ducts up to 10–15 bar (≤ rated pressure); stabilisation 10–15 min, hold 15–30 min, permissible drop ≤ 0.1–0.2 bar or ≤ 2–5 % of test pressure.

**Temperature effect** (ideal gas, constant volume): Δp = p_abs × ΔT / T.

### Worked example 4 – why stabilisation matters
Test 10 bar(g) = 11 bar abs, duct gas at 288 K. Sun on exposed duct ends / cooling by groundwater changes mean gas temperature by 3 K during hold:
- Δp = 11 × 3/288 = **0.115 bar** → exceeds a 0.1 bar criterion on its own. 1 K → 0.038 bar.
- **Rule:** test only buried/backfilled ducts (exposed lengths shaded), stabilise ≥ 15 min, log ground and air temperature; a "failed" test with Δp < 0.15 bar and no hissing → repeat after stabilisation before opening pits. Pre-test (before backfill) at lower pressure (e.g. 1–2 bar, soap/ultrasonic leak detection at couplers) to find coupler leaks while they are still accessible.

**DN90–DN250 crossing ducts:** DIN EN 1610 air method LD by analogy: p₀ 200 mbar, Δp 15 mbar, Kp = min(12/DN; 0.058) → t = ln(p₀/(p₀ − Δp))/Kp = ln(200/185)/0.058 = 1.34 min → 1.5 min.

---

## 5. Blowing length (fibre into duct)

L_blow ≈ L_ref × (1 − 0.1 per 90° cumulative bend) × f_safety (0.8) × f_route (undulation, couplers).
L_ref: Da50 smooth/ribbed with 6–12 mm cable: 1.5–3 km single shot; 10/8 mm micro-duct with micro-cable: 1–2 km [verify manufacturer, blowing equipment]; tandem/cascade blowing doubles it with intermediate access. Blowing speed 40–80 m/min.

### Worked example 5 – blowing sections
Section 1,600 m, cumulative bends 120°, L_ref 2,000 m: L_eff = 2,000 × (1 − 0.1 × 120/90) × 0.8 = 2,000 × 0.867 × 0.8 = **1,387 m** < 1,600 m → **NOT OK** → set an intermediate shaft/handhole near 800 m or require cascade blowing. Utilisation of a 1,000 m section: 1,000/1,387 = 72 % → OK. Place shafts at blowing-section limits = test-section limits = drum ends where possible.

---

## 6. AC interference – screening (inductive coupling)

Carson-Clem simplified mutual impedance (50 Hz, Ω/km): Z_m = π² f 10⁻⁴ + j 4π f 10⁻⁴ ln(D_e/d), D_e = 658 √(ρ/f) m.
EMF = Z_m × L_par × I_inducing × k (k = reduction factor: earth wires 0.5–0.7, parallel cables/rails; normal operation: residual/unbalance current 3I₀ ≈ 2–10 % of load).
Pipe voltage, long well-coated line with insulated ends: U_pipe ≈ EMF/2 at the ends of the exposure (simplified; real study uses distributed parameters – characteristic length; [verify with study]).
Conductive coupling at faults: tower/station EPR transfers via soil; keep pipe ≥ 10 m (orientation) from tower earthing [verify AfK 3/GW 22].

### Worked example 6 – 110 kV parallel exposure
Inputs: ρ = 100 Ωm, f = 50 Hz, d = 30 m, L_par = 1.06 km; normal load 600 A with 10 % unbalance; earth fault 5 kA with k = 0.6.
- D_e = 658 × √2 = **930.6 m**; Re = 0.0493; Im = 0.0628 × ln(31.02) = 0.2158 → |Z_m| = **0.221 Ω/km**.
- Normal: EMF = 0.221 × 1.06 × 60 = **14.1 V** → U_pipe ≈ 7 V < 60 V (GW 22-1 / EN 50443) → OK for safety; but > 4 V → check AC corrosion (example 7).
- Fault: EMF = 0.221 × 1.06 × 5,000 × 0.6 = **704 V** → U_pipe ≈ 352 V < 1,000 V short-term orientation (t ≤ 0.5 s) → OK, margin 65 %; touch voltage at test posts still to be checked vs DIN EN 50522 curve (≈ 200–500 V for 0.1–0.5 s [verify]) → gradient control at test posts or earthing.
- Sensitivity: d = 10 m → |Z_m| 0.289 (+31 %); ρ = 1,000 Ωm raises D_e ×3.2 and Z_m ≈ +25 %.

---

## 7. AC corrosion – current density at a coating holiday

J_ac = 8 · U_ac / (ρ · π · d), d = holiday diameter (1 cm² → d = 11.3 mm). Criterion DIN EN ISO 18086: J_ac < 30 A/m² (or J_ac/J_dc < 5) [verify]; U_ac target ≤ 15 V (≤ 4 V where ρ < 25 Ωm-ish [verify]).

### Worked example 7
| U_ac | ρ = 100 Ωm | ρ = 30 Ωm (peat, clay) |
|---|---|---|
| 4 V | 9.0 A/m² OK | 30.0 A/m² limit |
| 10 V | 22.5 A/m² OK | 75 A/m² NOT OK |
| 15 V | **33.8 A/m² NOT OK** | 113 A/m² NOT OK |
**Result:** in low-resistivity soil (peat, wet clay) even 4–10 V is critical → permanent AC mitigation (earthing via decouplers / zinc ribbon) and **holiday-free** acceptance (holiday test 100 % of field joints, DCVG after backfill). Small holidays are worse than large ones (J ∝ 1/d).

---

## 8. Earth electrodes, zinc ribbon, anode beds

- Vertical rod/borehole (Dwight): R = ρ/(2πL) · [ln(8L/d) − 1].
- Horizontal strip/ribbon at depth h: R ≈ ρ/(πL) · [ln(2L/√(d·h)) − 1] (d = equivalent diameter; zinc ribbon 12.7 × 14.3 mm ≈ 12.7 mm).
- n electrodes in parallel: R_n ≈ R₁/(n·η), η = 0.6–0.9 depending on spacing ≥ L.
- Horizontal anode bed (coke trench) with Dwight horizontal formula; I_max = (U_rect − U_back 2 V)/R_total; life = m × u / (I × c), FeSi c ≈ 0.25–0.5 kg/(A·a), utilisation u 0.6.

### Worked example 8 – AC earthing at an exposure
Target R ≤ 3 Ω [ANNAHME study], ρ = 100 Ωm.
- Drilled electrode L = 40 m, d = 0.2 m: R = 100/(2π·40) × (ln 1,600 − 1) = 0.398 × 6.378 = **2.54 Ω** → OK (margin 15 %). At ρ = 150 Ωm: **3.81 Ω** → NOT OK → L ≈ 60 m (+50 % drilling).
- Driven rod 10 m, d = 25 mm: **11.3 Ω**; 15 m: **7.9 Ω** → auxiliary/measuring earth only.
- Zinc ribbon 500 m in pipe trench at h = 1.5 m: R = 100/(π·500) × (ln(1,000/√(0.0127·1.5)) − 1) = 0.0637 × 7.89 = **0.50 Ω**; 200 m: **1.11 Ω**. Zinc ribbon is galvanically compatible (no decoupler needed for corrosion, but it drains CP current – include in CP current demand) and gives gradient control along the line.
- All non-zinc earths (Cu, galvanised, stainless) connected via DC decoupler (SSD/PCR) sized for steady-state AC (e.g. 45 A) and fault (3.7–10 kA [verify study]) with leads < 150 mm-ish low inductance.

---

## 9. Current-injection test (Stromeinspeiseversuch) – coating acceptance

Specific coating resistance r_u = R · A, A = π · D · L. Acceptance r_u ≥ r_u,req (often 10⁸ Ωm² for new 3LPE lines [verify spec]) → required R ≥ r_u,req / A; test current I = ΔU/R (ΔU = on-off shift, e.g. 0.3–0.5 V).

### Worked example 9 – DN 1000 (D = 1.016 m)
| Object | A (m²) | R required | I at ΔU 0.5 V |
|---|---|---|---|
| 10 km test section | 31,919 | ≥ **3,133 Ω** | ≤ 0.16 mA |
| 2 km section | 6,384 | ≥ 15.7 kΩ | ≤ 32 µA |
| 100 m trenchless pipe | 319 | ≥ **313 kΩ** | ≤ 1.6 µA |
**Result:** short trenchless pipes need high-resolution equipment, dry isolated pipe ends and no contact to casing/sheet piles; long sections need all earthing and decouplers disconnected. Sequence: backfill → test points connected → earthing/decouplers open → inject → evaluate → only then permanent earthing. Fail → DCVG/ACVG survey, excavate, repair, retest (allowance 1–3 repairs per 10 km [ANNAHME]).

---

## 10. Thermal check of cables next to dried/dewatered ground (screening)
I_new/I_rated ≈ √[(T_int + ρ_ref·G)/(T_int + ρ_dry·G)] (T_int = internal thermal resistance, G = geometric factor; IEC 60287). For a typical 18/30 kV trefoil at 1.0 m, moving ρ_soil from 1.0 to 2.5 K·m/W reduces ampacity by ≈ 20–30 % [verify with IEC 60287 calc]. → Thermally stable backfill (sand-cement/ Flüssigboden with ρ_th ≤ 1.2 K·m/W dried) where cables run next to drained trenches or hot pipelines.

---

## 11. Production and cost build-up (link to PRODUCTION_RATES.md)
Hours = quantity / rate × crew size; EP = (labour h × Mittellohn + plant h × BGL rate + material + NU) × surcharges (EST). Always add: fault-finding share (20–40 % of test time without pre-test), repair pits (€ 1.2–2.0 k each [ANNAHME]), standby of excavator + 2 men for test crews.
