# METHODS – open-cut and casing crossings (XNG)

Conventions: SI units; kN, m, kPa (= kN/m²), MPa. γ = unit weight. [ANNAHME] = assumption to be replaced by project data. All methods are **tender/pre-design level**; signed calculations (LOD 300) by a qualified Tragwerksplaner / checking engineer where required by the authority.

---
## M1 Wall thickness and design factor at gas crossings (DVGW G 463 / DIN EN 1594)
Barlow hoop stress: σ_h = p_d · D_a / (2 · t_min); design factor S = R_t0.5 / σ_h (or utilisation f0 = σ_h / R_t0.5).
- Inputs: design pressure p_d (MOP/DP, MPa), outside diameter D_a, minimum wall t (nominal minus negative tolerance if the client spec says so), SMYS R_t0.5.
- Typical: line pipe S ≈ 1.6 (f0 ≈ 0.625); crossings of roads/rail/water and special sections S ≈ 1.8–1.9 (TSO standards) [verify client spec].
- Use: decides crossing pipe wall; protects against third-party damage and adds stiffness – replaces a casing for gas.

## M2 External loads on a buried pipe without casing (earth + traffic)
- Earth (prism) load: p_E = γ · h (kPa) – conservative for flexible steel pipe.
- Traffic (tender check): LM1 tandem (2 × 300 kN axles, 1.2 m apart, wheels 2.0 m apart, contact 0.4 × 0.4 m) spread 1:2 (≈ 1:1 each side, i.e. +h in each direction): p_T ≈ 600 / ((1.2 + 0.4 + h)(2.0 + 0.4 + h)) + 9 kPa UDL. Road authority may require SLW 60 / LM1 per ARS or DWA-A 127 tables – use their model in the final check.
- Flexible pipe deflection (modified Iowa formula): Δy/D = K · (D_L · p_E + p_T) / (EI/r³ + 0.061 · E′)
  - K bedding constant 0.083–0.11 (use 0.1); D_L lag factor 1.0–1.5; EI/r³ = E · t³/12 / r³ (per unit length, kPa); E′ modulus of soil reaction: 1–3 MPa loose/uncompacted, 5 MPa medium compacted sand, 7–10 MPa well compacted granular.
  - Limits: steel with 3LPE ≤ 3–4 % (long term); with cement lining/concrete coating ≤ 2 % [verify spec].

## M3 Casing pipe (RC) indirect design – tender sizing
- Total load W = p_E · B_c + p_T · B_c (kN/m), B_c outside diameter of casing.
- Required crushing load FN_req = W · γ_F / L_f; γ_F ≈ 2.2 against failure (ATV-A 127 practice for RC pipes) [verify], bedding factor L_f ≈ 1.5–1.9 for 90–120° compacted granular bedding, ≈ 1.1 flat bedding [ANNAHME by bedding detail].
- Choose DIN EN 1916 / DIN V 1201 class with FN ≥ FN_req; class number = FN / (DN/1000).
- Construction stage: check lowest cover with crane outrigger / compactor loads (often governing): outrigger pad load P spread 1:2 → p = P / ((a + h)(b + h)).
- Casing dimension chain: ID_casing ≥ OD_carrier,coated + 2 · h_spacer + tolerance (≥ 50 mm; ≥ 100 mm for DN ≥ 1600 or curved alignment).

## M4 Carrier insertion (pull-in/push-in through casing)
F = μ · w · L (+ breakaway factor 1.5); μ: steel rollers 0.05–0.10, PE runners on concrete 0.25–0.35 (dry), 0.15–0.2 lubricated; steel on concrete 0.5–0.6. Winch/excavator capacity ≥ 1.5 · F; anchor (deadman) check: passive earth resistance or pile anchor. Spacer spacing s from allowable runner load: s ≤ P_runner,allow · n_runners,loaded / w; typical 1.5–3.0 m.

## M5 Annulus grouting stages (uplift of the carrier)
- Buoyant force of a fully submerged carrier: U = γ_grout · π · D²/4. Partial: U(h) = γ_grout · A_seg(h), A_seg = R²/2 · (θ − sin θ), θ = 2 · arccos((R − h)/R), h = grout height above carrier invert.
- Requirement: U(h) ≤ (G_pipe + G_ballast) / γ_UPL (γ ≈ 1.1). Stage the lifts; next lift only when the previous has set (≥ 12–24 h, check initial set of flowable fill / Dämmer).
- Grout: Dämmer / low-strength flowable fill, γ 12–18 kN/m³, q_u 0.3–2 MPa, low shrinkage; volume = (A_casing,in − A_carrier,out − spacer volume) · L · 1.05–1.10 losses; vents at crown at the high end; pressure ≤ casing/carrier allowable (often ≤ 0.5–1.0 bar at crown).

## M6 Buoyancy of the pipeline at wet crossings (watercourses, flooded trench, peat)
- Uplift per m: U = γ_w · π · D_c²/4 (D_c incl. coating); γ_w = 10.0 kN/m³ fresh water, up to 10.5–11 with suspended silt; in liquefiable or soupy peat use fluid γ of the slurry.
- Resisting: G_pipe (empty, steel + coating) + effective soil cover G_s = γ′ · D_c · h_s (only if cover is guaranteed: no scour, not removed by bed maintenance, not peat/gyttja) + weights.
- Safety: (G_pipe + G_weights + G_s) ≥ γ_UPL · U, γ_UPL 1.1 (client may require 1.15–1.25 and ignore soil cover in watercourses).
- Saddle weight submerged: G′ = m · g − V · γ_w (V = m / ρ_c, ρ_c 2.3–2.4 t/m³). Spacing s = G′ / (γ_UPL · U − G_pipe − G_s).

## M7 Deepened crossings under existing pipelines (bundles)
- Required depth: z_crown,new = cover_foreign + D_foreign + clearance (operator: 0.5–1.0 m typical for HP gas; 0.2–0.4 m low pressure) [operator value governs].
- Extra depth Δ = z_sole,deep − z_sole,normal. Transition with elastic bending (two reverse arcs): length per side L_t = 2 · √(R · Δ) (small-angle, y = x²/2R); R ≥ client minimum (often 500–1000 · D, e.g. 700 m for DN 1000) [verify]. Induction bends (e.g. 3D, 5–15°) shorten L_t to a few metres but add 4 bends + golden welds/NDT.
- Extra excavation V ≈ B_avg · (L_t · Δ /2 · 2 + L_flat · Δ) (two transitions of average extra depth Δ/2).
- Protection of the foreign line: locate by probe holes (Suchschlitze, by hand/vacuum), support if exposed span > operator limit (typ. 3–6 m) with slings/beams, no machine within 1.0 m beside / 0.5 m above (typical), backfill around foreign line by hand in sand with compaction by light plate, marker tape/protective slab between lines if required.

## M8 Pit and trench dewatering at crossings (first estimate, hand over to GEO)
- Sichardt range: R = 3000 · s · √k (m; s drawdown m, k m/s).
- Equivalent well of a pit: r_0 = √(A/π). Unconfined: Q = π · k · (H² − h²) / ln(R/r_0); confined: Q = 2π · k · M · s / ln(R/r_0).
- Add 20–50 % for sheet-pile leakage and rain; Fe-rich water → treatment; volume = Q · pumping days · 24.

## M9 Vibration at foreign lines (sheet piles, compaction)
- Attenuation: v(r) = v_1 · (r_1 / r)^n, n = 0.8–1.5 (geometric + material damping); calibrate v_1 at r_1 by trial driving with geophone at the line.
- Limit: operator value (often 30 mm/s resultant) or DIN 4150-3 buried-pipe guide values (steel welded higher) – take the lower. Minimum distance for vibratory driving: r_min = r_1 · (v_1 / v_lim)^(1/n) × 1.5 safety. Inside r_min: press-in (silent piler) or pre-auger + press.

## M10 Pit stability and sheet-pile length (tender level)
- DIN 4124 limits; above → EAB analysis. Cantilever sheet pile embedment t ≈ 1.2–1.5 · H for H ≤ 3.5 m in medium sand; propped (one level) t ≈ 0.6–0.8 · H. Pile length L = H + t + freeboard 0.3–0.5 m → choose LV length class (e.g. ≤ 12 m, 13…18 m Zulagen).
- Hydraulic heave (HYD): check when pit sole is in fine sand with head difference: i_exit ≤ γ′/(γ_w · η); otherwise deeper toe or dewatering outside. Watertight pit with underwater concrete: uplift of slab γ_c · d ≥ 1.1 · γ_w · h_w (+ tension piles).
- Load near traffic: 0.5 · (e_a + e_0) increased earth pressure next to roads; road load 10–20 kPa; crane loads separately.

## M11 Traffic phase, signals and VAO
- Duration per phase = saw-cut/break-out + excavation + pipe/casing + backfill & compaction (n layers × test) + base course (+ provisional asphalt). Full closure = 1 phase; half-side = 2 phases + switch day.
- One-lane alternating signals: capacity per direction ≈ s · g/C (s ≈ 1,600–1,800 veh/h green, g green time, C cycle); single-lane length ≤ ~ 100–150 m typical; clearance time ≈ (L + 10 m)/v. Check degree of saturation x = q/c ≤ 0.85.
- VAO filing date = start − lead time (2–6 weeks; + 2 weeks in holiday season/when detours involve other authorities). Bus/school routes and emergency services consulted before filing.

---
## Worked examples (numbers computed; [ANNAHME] values marked)

### WE1 – Crossing pipe wall for DN 1000 gas, MOP 100 bar, L485ME (M1)
p = 10.0 MPa, D_a = 1,016 mm, R_t0.5 = 485 MPa.
| t (mm) | σ_h = p·D/(2t) | S = 485/σ_h | Use |
|---|---|---|---|
| 16.9 | 300.6 MPa | 1.61 | line pipe |
| 19.5 | 260.5 MPa | 1.86 | road/water/bundle crossings |
| 20.3 | 250.2 MPa | 1.94 | rail crossing (owner rule) |
Result: crossing pipe 19.5 mm gives S 1.86 ≥ 1.8 target → OK, margin 3 %. Cost driver: heavier pipe (+15 % steel), extra golden welds/tie-ins at each end of the crossing string.

### WE2 – Deflection of an uncased DN 1000 crossing under a county road (M2)
h = 1.5 m cover, γ = 20 kN/m³ → p_E = 30 kPa. LM1 at 1.5 m: 600/((1.2+0.4+1.5)(2.0+0.4+1.5)) + 9 = 600/12.09 + 9 = 58.6 kPa; use p_T = 50 kPa as dynamic-reduced design value [ANNAHME – replace with authority model]. K = 0.1, D_L = 1.5.
| t | EI/r³ (kPa) | E′ 3 MPa | E′ 5 MPa | E′ 7 MPa |
|---|---|---|---|---|
| 16.9 mm | 678 | 1.10 % | 0.97 % | 0.86 % |
| 19.5 mm | 1,049 | 0.77 % | 0.70 % | 0.64 % |
Result: ≤ 1.1 % vs limit 3 % → OK, margin > 60 %. Lesson: compaction (E′) moves deflection about as much as +2.6 mm wall – specify pipe-zone compaction under roads (DPr ≥ 97 %).

### WE3 – RC casing DN 2600 under a federal road (M3)
B_c = 3.10 m (wall 0.25 m), cover 2.3 m, γ 20 → p_E = 46 kPa → W_E = 142.6 kN/m. LM1 at 2.3 m: 600/((3.9)(4.7)) + 9 = 41.7 kPa → W_T = 129.4 kN/m. W = 272.0 kN/m. γ_F = 2.2, L_f = 1.6 (120° granular bedding) [ANNAHME].
FN_req = 272.0 · 2.2 / 1.6 = 374 kN/m → choose FN ≥ 390 kN/m (class 150) → utilisation 0.96 → CHECK in final DWA-A 127 calc (little margin; a 90° bedding would need class 175+). Construction stage: 25 t crane outrigger 250 kN on 1.0 × 1.0 m mat at 1.0 m cover → p = 250/(2.0 · 2.0) = 62.5 kPa > LM1 → place cranes outside 1 × D of the casing or on load-spreading mats until cover ≥ 2 m.

### WE4 – Staged annulus grouting, DN 2200 water carrier in DN 2600 casing (M5)
Carrier OD coated 2.246 m; steel 2.235 × 20 mm → 10.93 kN/m, cement lining 15 mm → 2.36 kN/m, G = 13.29 kN/m. Grout γ = 15.7 kN/m³ [ANNAHME 1.6 t/m³].
- Full lift: U = 15.7 · 3.962 = 62.2 kN/m ≫ 13.29 → uplift 48.9 kN/m: **one-lift grouting not allowed**.
- Stage 1 limit: U ≤ 13.29/1.1 = 12.1 kN/m → A_seg ≤ 0.77 m² → h ≈ 0.55 m above carrier invert (U = 11.8 kN/m, margin 2.6 %). Take 0.50 m (U 10.3).
- With water ballast in carrier (ID 2.175 m → 36.4 kN/m): G = 49.7 kN/m → stage 2 up to U ≤ 45.2 kN/m → h ≈ 1.50 m; stage 3 to crown after stage 2 set (set grout anchors the carrier).
- Without ballast: 4–5 lifts of ~0.5 m, each needing set time → 3–5 working days per casing instead of 2.

### WE5 – Buoyancy at an open watercourse crossing, DN 1000 gas pipe (M6)
t = 19.5 mm → steel 4.79 kN/m + PE/GRP coating 0.20 kN/m = G 4.99 kN/m. D_c = 1.053 m → U = 10.0 · 0.871 = 8.71 kN/m. Net uplift 3.72 kN/m.
Required weight: 1.1 · 8.71 − 4.99 = 4.59 kN/m (soil cover ignored in the bed – maintenance dredging).
Saddle 2.0 t, ρ 2.4 t/m³: G′ = 19.62 − 0.833 · 10 = 11.29 kN → s = 11.29/4.59 = 2.46 m → **one saddle every 2.4 m**. Düker length 30 m between rising legs + 2 × 10 m wet trench → 50 m / 2.4 = 21 saddles per crossing.
If cover in sand counted outside the bed (γ′ = 10, h = 2.0 m): G_s = 21.1 kN/m ≥ uplift → no weights there. In peat (γ′ ≈ 1): G_s = 2.1 kN/m < 4.59 → weights also needed in peat sections. Lesson: count weights per wet crossing and per peat km; LV quantities based only on watercourses can be an order of magnitude low.

### WE6 – Deepened crossing under an existing DN 600 HP gas line (M7)
Foreign line cover 1.20 m, OD 0.61 m, operator clearance 1.0 m [ANNAHME operator]. New crown depth 1.20 + 0.61 + 1.00 = 2.81 m; invert 3.83 m; sole with 0.20 m bedding 4.03 m. Normal sole (1.0 m cover + 1.016 + 0.2) 2.22 m → Δ = 1.81 m.
Elastic bending R = 700 m: L_t = 2 · √(700 · 1.81) = 71.2 m per side → deepened zone ≈ 152 m incl. 10 m flat. Extra excavation ≈ 2.2 m · (2 · 71.2 · 0.905 + 10 · 1.81) = 2.2 · (128.9 + 18.1) = **323 m³** per crossing, mostly below groundwater → sheet piles in the flat zone (≈ 2 × 14 m × 7.5 m = 210 m²) and wellpoints over ~ 60 m.
Option induction bends 4 × 10° (3D): transition ~ 2 × 12 m → extra excavation ≈ 70 m³, but + 4 bends, + 8 welds (100 % NDT), + 3–4 working days crew time. Choose bends where groundwater/peat makes the long deep transition expensive; choose elastic where dry and wide.

### WE7 – Dewatering inflow of a crossing pit (M8)
Pit 8 × 6 m, sole 4.0 m below GL, GW 0.5 m bgl, target 0.5 m below sole → s = 4.0 m; aquifer base 10 m below GW: H = 10, h = 6; k = 5·10⁻⁴ m/s.
R = 3000 · 4 · √(5·10⁻⁴) = 268 m; r_0 = √(48/π) = 3.91 m; Q = π · 5·10⁻⁴ · (100 − 36)/ln(268/3.91) = 0.0238 m³/s = **86 m³/h** (+30 % → 112 m³/h design). 10 pumping days → ≈ 26,900 m³ → must be within the water-law permit volume and treatment capacity.

### WE8 – Vibro-driving distance to an HP gas line (M9)
Trial driving: v_1 = 12 mm/s at r_1 = 6.0 m; n = 1.2 [ANNAHME]; operator limit 30 mm/s.
r_min = 6.0 · (12/30)^(1/1.2) = 6.0 · 0.466 = 2.8 m → with factor 1.5 → **4.2 m**. Sheet piles closer than 4.2 m to the foreign line: press-in (rate 60–150 m²/d instead of 150–300 m²/d vibro) → for 210 m² in the zone: ≈ 2–3 days instead of 1 day; silent piler mobilisation ≈ €8–15 k [ANNAHME].

### WE9 – Half-side closure of a county road with signals (M11)
ADT 4,000 veh/d, peak hour 10 % = 400 veh/h, 50/50 split → q = 200 veh/h per direction. Single-lane section 60 m, v 30 km/h → clearance ≈ (60 + 10)/8.3 = 8.4 s per direction. Cycle C = 80 s, green g = 25 s per direction (2 × 25 + 2 × 8.4 + amber/red ≈ 80 s). c = 1,800 · 25/80 = 562 veh/h; x = 200/562 = 0.36 → OK (queue < 10 vehicles).
Durations (DN 1000 gas, road 6.5 m + verges, cover 1.5 m, trench box, crossing pipe pre-welded): per half: break-out 0.5 d, excavation & box 1 d, pipe placing/joint 1 d (inside pre-welded string), backfill 6 layers × 0.3 m with tests 1.5 d, base course + provisional asphalt 1 d → 5 d; switch 0.5 d; second half 5 d → **≈ 10.5 WD with signals** vs **5–6 WD with full closure**. Final surface course later (1 d, combined with other crossings).
