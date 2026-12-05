# GEO – Methods, formulas and worked examples

Units: kN, m, kPa (= kN/m²), m/s, m³/h. γw = 10 kN/m³. Steel γ = 78.5 kN/m³. Concrete γ = 24, γ' = 14 kN/m³. All typical values are orientation only – the Baugrundgutachten governs; mark every assumption [ANNAHME].

## 0 Typical soil parameters (orientation, characteristic)
| Soil (DIN 18196) | γ / γ' (kN/m³) | φ' (°) | c' (kPa) | Es (MN/m²) | kf (m/s) | Loose/bank factor | Comp./bank factor |
|---|---|---|---|---|---|---|---|
| Sand SE/SW medium dense | 18–19 / 10–11 | 30–35 | 0 | 30–80 | 1e-5 – 5e-4 | 1.10–1.15 | 0.92–0.95 |
| Gravel GW/GI | 19–21 / 11–12 | 35–38 | 0 | 80–150 | 1e-3 – 1e-2 | 1.15–1.20 | 0.95 |
| Silty sand SU/SU* | 19–20 / 10–11 | 27.5–32.5 | 0–2 | 15–40 | 1e-7 – 1e-5 | 1.15–1.20 | 0.92 |
| Loess/silt UL stiff | 19–20 / 9–10 | 27.5 | 5–10 | 8–15 | 1e-8 – 1e-6 | 1.20–1.25 | 0.90 |
| Clay TL/TM stiff | 19–20 / 9–10 | 22.5–25 | 5–15 | 5–12 | < 1e-8 | 1.25–1.35 | 0.90–0.95 |
| Till (Geschiebemergel) | 21–22 / 11–12 | 27.5–30 | 5–15 | 20–50 | 1e-9 – 1e-7 | 1.25–1.30 | 0.95 |
| Peat HN/HZ | 10.5–12 / 0.5–2 | 15 (drained) | 2–5 | 0.3–1 | 1e-7 – 1e-5 | 1.0 (water!) | n/a |
| Organic silt OU | 15–17 / 5–7 | 20–22.5 | 2–5 | 1–3 | 1e-9 – 1e-7 | 1.20 | n/a |

DPH (heavy dynamic probe) in sand, guide: N10 < 3 very loose, 3–7 loose, 7–15 medium dense, > 15 dense. Consistency I_c = (w_L – w)/(w_L – w_P): < 0.5 pulpy, 0.5–0.75 soft, 0.75–1.0 stiff, > 1.0 semi-solid.

## 1 Trench geometry
- Depth to sole: T = cover c + OD_coated + bedding b_u (b_u 0.10–0.20 m; 0.15 m + 0.05 m per DN 1000 is a common gas/water rule [ANNAHME]). Height of slope below stripped planum: H = T – topsoil.
- Bottom width B: DIN EN 1610 Tab. 1 (b = OD + x) and Tab. 2 (by depth), whichever larger; pipeline practice: gas DN 600–1400 sloped trench B = OD + 0.4–0.6 m (lowering-in tolerance, padding access); water DN ≥ 1600 B = OD + 0.40 (β ≤ 60°) and OD + 1.00 shored. Weld/tie-in holes: +1.0–1.5 m width, +0.5–0.7 m depth, length 2–3 m, at every tie-in, golden weld, bend and coating repair.
- Area per metre: A = (B + B + 2H/tanβ)/2 · H, plus berm b_B over upper height h_o: ΔA = 2 b_B h_o.
- Head holes, over-excavation: +3–5 % (open route), +10 % in peat or unstable sand.

**WE-1 Trench DN 1000 gas, sand, 45°.** OD 1.022 m (3LPE), c = 1.2 m, b_u 0.2 m → T = 2.42 m; topsoil 0.35 m → H = 2.07 m; B = 1.60 m (OD + 0.58). Top width = 1.60 + 2 × 2.07 = 5.74 m; A = (1.60 + 5.74)/2 × 2.07 = **7.60 m²/m**. Same in stiff till at 60°: top 3.99 m, A = 5.79 m²/m (–24 %). Result: zone split by soil changes trench volume by a quarter – never price one average section.

**WE-2 Trench DN 2200 water, stiff loess loam, 60°, berm.** OD 2.25 m, B = OD + 0.40 = 2.65 m; H = 3.6 m below planum. Top width = 2.65 + 2 × 3.6/tan60° = 6.81 m; A = (2.65 + 6.81)/2 × 3.6 = **17.0 m²/m**; with 1.0 m berm at 2.0 m depth (upper slope h_o = 1.6 m): +2 × 1.0 × 1.6 = 3.2 → **20.2 m²/m**. A trench at the LV-implied 3.30 m bottom width adds 0.65 × 3.6 = 2.3 m³/m (≈ +12 %) excavation and the matching bedding import. Margin: check strip width (topsoil windrow + slope top 6.8 + 2 × 1 m berm + spoil 8–10 m + haul road 6–7 m).

## 2 Slope stability and distances
- DIN 4124 standard angles only if: H ≤ 5 m, no water seepage in the face, no surcharge in the load-free strip, no disturbed/loose fill, no fissured cohesive soil. Otherwise DIN 4084 slip-circle (GEO-3, γφ = γc = 1.25 BS-P / 1.15 BS-T).
- Infinite-slope check for dry sand: FS = tanφ'/tanβ. φ' 32.5°, β 45° → FS = 0.64/1.0 = 0.64 → a 45° sand slope stands only by apparent cohesion/capillarity → keep short, dewatered, no seepage; with seepage parallel to face FS ≈ (γ'/γ) tanφ'/tanβ ≈ 0.33 → slope runs; hence drawdown ≥ 0.5 m below sole before excavation.
- Culmann wedge with heap surcharge (quick check): driving T = W sinθ, resisting = c'L + W cosθ tanφ'; scan θ; μ = T_d / R_d ≤ 1.0.
- Heap and plant: spoil ≥ 2 m from crest (or calc), 45 t excavator ≥ 1–2 m; sidebooms on the slope side need calc (lifting side pressure 100–160 kPa).

## 3 Trench shoring (Grabenverbau, Gleitschiene)
- Earth pressure (dry, non-cohesive): Ka = tan²(45° – φ'/2) (δ = 0, conservative). E_ah = ½ γ H² Ka + p Ka H (+ water if not drawn down). Redistribute to rectangle for strutted/box systems (EAB): e = E_ah / H. Design: × 1.35 (BS-P) or 1.20 (BS-T) on G; 1.50/1.30 on Q.
- Minimum surcharge for trenches next to traffic/plant: 10 kPa equivalent (DIN 4124) or SLW/ crane loads separately; for 40 t plant at crest use Boussinesq or 20–30 kPa.
- Compare e_d with the manufacturer's permitted pressure for box/slide rail type, width, plate height and strut spacing (typical light boxes 20–35 kPa, heavy slide rail 50–80+ kPa [verify per catalogue]). Pipe passage: clear height under lowest strut ≥ OD + bedding + lifting gear; for DN ≥ 1400 use slide rail with portal frames or extended passage struts.
- Water: boxes are not watertight; in water-bearing sand the drawdown must be below sole before installation, else sheet piles.

**WE-3 Slide-rail shoring, 4.5 m deep, dewatered sand.** φ' 32.5°, γ 19, p = 10 kPa. Ka = 0.301; E_ah = ½ × 19 × 4.5² × 0.301 + 10 × 0.301 × 4.5 = 57.9 + 13.5 = **71.4 kN/m**; e = 15.9 kPa; e_d (BS-T 1.2) = **19.1 kPa**. Typical double slide rail permits ≫ 19 kPa → utilisation ≈ 0.3–0.5 [verify catalogue]; governs = strut passage for the pipe and the 6 m DGUV limit for edge/frame-supported devices. If groundwater were only 2 m below GOK (not drawn down): water pressure at sole 25 kPa + effective earth pressure → e_d > 40 kPa and piping below the open sole → sheet piles + wells.

## 4 Sheet piles (cantilever, Blum)
- Cantilever, free earth support with fixed toe (Blum): moment equilibrium about toe: Ka γ (H + t)³ = Kp,d γ t³ with Kp,d = Kp/γR,e (1.40 BS-P, 1.30 BS-T). Embedment t from (H + t)/t = (Kp,d/Ka)^(1/3); add 20 % for the counter-force (t_total = 1.2 t).
- Max moment at zero shear x below dredge: Ka (H + x)² = Kp,d x²; M = γ Ka (H + x)³/6 – γ Kp,d x³/6.
- Section: W_req = M_d/(f_y/γM0), f_y 355 MPa S355GP (or 240/270/320 grades), γM0 1.0–1.1. Choose for driveability too (dense sand/gravel, stones → heavier section, pre-drilling).
- Strutted pits (4–7 m): one strut level, redistributed pressure (EAB), free earth support → embedment ~ 0.5–0.8 H.
- Hydraulic failure (HYD): with water inside the pit, required embedment from flow net or i_exit ≤ i_crit/γ; avoid by drawdown outside.

**WE-4 Cantilever sheet pile, crossing pit 4.0 m, dewatered sand.** φ' 30°, γ 19, Ka 0.333, Kp 3.0, Kp,d = 3.0/1.4 = 2.14. (H + t)/t = (2.14/0.333)^(1/3) = 1.86 → t = 4.0/0.86 = 4.65 m → 1.2 t = **5.6 m**, pile length **9.6 m** (≈ 2.4 H). Zero shear x = 4.0/(√(2.14/0.333) – 1) = 2.61 m; M_k = 19 × 0.333 × 6.61³/6 – 19 × 2.14 × 2.61³/6 = **184 kNm/m**; M_d (× 1.2) = 221 kNm/m; W_req = 221/(355/1.1) = **685 cm³/m** → mid-weight U/Z section (≈ 700–1,200 cm³/m class) [verify catalogue]. Lesson: a single strut at 1.0 m cuts pile length to ~7 m and section to ~400–500 cm³/m; with a 4 m wide pit, strutting is cheaper than cantilevers. Material area ≈ 2.4 × visible area – check how the LV measures (visible wall m² vs. driven m²).

## 5 Groundwater lowering
### 5.1 Formulas
- Sichardt range of influence: **R = 3000 s √k** (R, s in m, k in m/s; empirical). Kusakin (unconfined): R = 575 s √(k H).
- Single well, unconfined (Dupuit-Thiem): Q = π k (H² – h²)/ln(R/r).
- Equivalent well for a pit (a × b): r_A = √(a b/π); Q from the formula with R + r_A.
- Long trench (line sink), both sides, unconfined: **q = k (H² – h²)/R** per metre of trench (m³/s/m); add two "half wells" at the front ends: Q_ends = π k (H² – h²)/ln(R/r0).
- Confined aquifer of thickness M: q = 2 k M s/R per metre (two-sided).
- Max inflow capacity of a well/wellpoint (Sichardt): **q_max = 2 π r h_f √k / 15** (m³/s; r filter radius, h_f wetted filter length).
- Number of wells n = Q × 1.2 / q_max (spare 20 %). Wellpoint spacing 0.75–2.0 m (fine sand → close, coarse → wide).
- Suction lift limit: practical drawdown at the wellpoint ≤ 4–5 m below header (vacuum 6–8 m water column minus losses). Deeper → second stage, deep wells or ejectors.
- Required drawdown: to ≥ 0.5 m below the trench sole (≥ 1.0 m in fine sand prone to piping, below pits with sheet piles check HYD).
- Pumping durations per stretch: lead (drawdown) 3–10 d + open trench time + backfill/recovery 3–7 d; typical 15–25 d per 100 m of a moving front; crossings 20–40 d; pits 40–90 d.
- Volume: V = Σ (q_stretch × days). A permit computed "Q_section × T_section" overstates by L_section/L_front (often × 2–3).

### 5.2 Hydraulic energy and fuel
P_el = ρ g Q H_man / η (η 0.45–0.6 for vacuum + centrifugal wellpoint pumps, 0.55–0.7 submersible). Diesel ≈ 0.25 l per kWh shaft; electricity from grid preferable for > 6 weeks at one site.

### 5.3 Iron and solids
Fe(II) oxidises on aeration → Fe(OH)₃ ≈ 1.91 × Fe mass. Sludge at 2–4 % DS. Settling: surface loading 0.5–1.5 m/h for iron flocs (lamella separators raise effective area × 6–10). Limits are permit-specific (Fe 1–3 mg/l, AFS 50–100 mg/l, pH 6.5–8.5, O₂ ≥ 5–7 mg/l [verify per permit]). Fe > 20–50 mg/l → chemical oxidation (H₂O₂ / KMnO₄) + flocculant, or re-infiltration.

**WE-5 Moving trench front, sand aquifer.** k = 5e-4 m/s, saturated thickness H = 20 m above base, drawdown s = 2.5 m (water level 0.5 m below sole) → h = 17.5 m. R = 3000 × 2.5 × √5e-4 = **168 m**. q = 5e-4 × (400 – 306.25)/168 = 2.80e-4 m³/s/m = **1.01 m³/h per m** = 101 m³/h per 100 m. Ends (r0 = 2 m): π × 5e-4 × 93.75/ln(84) = 0.0333 m³/s = **120 m³/h**. Active front 300 m: Q = 302 + 120 = **422 m³/h**. Pumping per 100 m stretch 21 d → 101 × 24 × 21 = 50,900 m³ per 100 m → ≈ 0.51 Mm³/km (+ ends) → 4 km section ≈ **2.0 Mm³**. A permit written as "whole 4 km section (4,040 m³/h) for the whole section duration (≈ 60 d)" = 5.8 Mm³ – factor ≈ 2.9 over the moving-front reality. Keep the permit envelope; plan plant, fuel and treatment on the front (422 m³/h), not on 4,040 m³/h.

**WE-6 Wellpoint count and pumps for WE-5.** Jetted wellpoint with sand filter r = 0.10 m, h_f = 1.0 m: q_max = 2π × 0.10 × 1.0 × √5e-4/15 = 9.4e-4 m³/s = **3.4 m³/h**. n = 422/3.4 = 125 → × 1.2 = **150 wellpoints** on 300 m front = one line at 2.0 m spacing, or two lines at 4 m – choose one line at 1.5 m (200 points) on the deep side for drawdown shape. Pumps: 150 m³/h vacuum pumps per 100 m header → 4 sets incl. 1 stand-by. Energy: H_man ≈ 15 m (suction 5 + friction 3 + discharge 7), η 0.5 → P = 1000 × 9.81 × 0.117 × 15/0.5 = **34.5 kW** → diesel ≈ 207 l/d for the front (≈ € 300–350/d fuel at 1.5–1.7 €/l [ANNAHME]). Grid connection only worthwhile at fixed pits.

**WE-7 Iron treatment for WE-5.** Fe = 10 mg/l → 4.2 kg/h Fe → **193 kg/d dry sludge**, ≈ 6.4 m³/d at 3 % DS. Settling surface at 1.5 m/h: 422/1.5 = **281 m²** – ≈ 10–14 standard settling containers (20–30 m² each) or 2 lamella units. Treatment plant capacity must cover the peak of overlapping fronts + pits, not the average; budget sludge disposal (≈ 45 t wet per week).

**WE-8 Deep wells at a crossing pit.** Pit 24 × 4 m, sole 6 m below GOK, water at 1 m → s = 5.5 m, k = 3e-4, H = 25 m, h = 19.5 m. r_A = √(96/π) = 5.5 m. R = 3000 × 5.5 × √3e-4 = 286 m. Q = π × 3e-4 × (625 – 380)/ln((286 + 5.5)/5.5) = 0.231/3.97 = 0.058 m³/s = **209 m³/h**. Well DN 400 bore (r = 0.2 m), h_f = 8 m: q_max = 2π × 0.2 × 8 × √3e-4/15 = 0.0116 m³/s = 42 m³/h → n = 209 × 1.2/42 = **6 wells** (2 per long side + 1 per end), 10–12 m deep, 7.5 kW submersibles. 60 d operation ≈ 0.30 Mm³.

## 6 Buoyancy (Auftrieb)
- Uplift per m: F_A = γw π OD²/4 (OD incl. coating; concrete coating adds volume and weight).
- Pipe weight: G = π (OD – t) t γ_steel + coating (+ lining: CML γ 23 kN/m³).
- Soil prism over pipe (vertical prism, friction neglected): W_s = γ' [OD c + OD²(1 – π/4)/2].
- UPL (DIN EN 1997-1/DIN 1054): γG,dst F_A ≤ γG,stb (G + W_s + W_ballast'/s); γG,dst = 1.05, γG,stb = 0.95. Client/DVGW practice often requires global η = (G + W_s + W')/F_A ≥ 1.1 (some 1.2 in watercourses) – use the stricter.
- Construction state: empty pipe floats when submerged segment area × γw > G. Floating water height h_f from segment area A(h) = R² arccos((R – h)/R) – (R – h)√(2Rh – h²).
- Ballast spacing: s = 0.95 W' / (1.05 F_A – 0.95 (G + W_s)).

**WE-9 DN 1000 gas (1016 × 16.9, 3LPE).** G = π × 0.9991 × 0.0169 × 78.5 = 4.16 + coating 0.11 = **4.27 kN/m**; F_A = 10 × π/4 × 1.022² = **8.20 kN/m**. Floats empty at **0.53 m** water above invert. Required cover (design water at GOK): mineral sand γ' 9 → c = **0.41 m**; loose mixed γ' 6 → 0.67 m; humic γ' 4 → **1.06 m** (fails at 1.0 m, passes at 1.2 m); peat γ' ≈ 1 → ballast. Concrete set-on weight 1.0 m³ (W' = 14 kN): s = 0.95 × 14/(1.05 × 8.20 – 0.95 × 4.27) = **2.92 m** → 343 weights/km without soil credit (η 1.1 check: 14/(1.1 × 8.20 – 4.27) = 2.94 m). Lesson: in peat stretches the ballast count is 300–500/km; LVs often carry a fraction → quantity finding.

**WE-10 DN 2200 water (2235 × 22.5, unlined, PE-coated OD 2.249).** G = π × 2.2125 × 0.0225 × 78.5 = **12.3 kN/m**; F_A = **39.7 kN/m** (3.2 × G). Floats empty at **0.78 m** water above invert. Required cover (UPL, soil prism): γ' 8 (loose saturated) → **1.52 m**; γ' 10 → 1.17 m; γ' 11 (≥ 97 % DPr) → **1.04 m**. With cement-mortar lining 15 mm (+2.4 kN/m [ANNAHME]) required cover drops ≈ 0.10 m. Lesson: in water mains, compaction quality IS the buoyancy proof – a cover of 1.2–1.5 m passes only with compacted mineral backfill; specify DPr and test it, or ballast. Never flood the trench (rain) before ≥ 1.0 m backfill: a 2 h storm filling 0.8 m lifts the pipe off its bed.

## 7 Soft soils, peat, soil replacement, mats
- Peat bearing (undrained, short-term): q_ult ≈ 5.14 c_u + q; c_u peat 5–15 kPa → q_ult 25–80 kPa → allowable 15–40 kPa. Sidebooms/45 t excavators (60–160 kPa) need mats/plates/sand body.
- Load spread through granular layer (2:1 or 1:1.5 in sand): σ_z = Q/((B + z)(L + z)). Odemark for a 2-layer modulus: h_eq = h (E1/E2)^(1/3).
- Soil replacement depth z: remove peat to bearing sand if peat base ≤ 2.0–2.5 m below sole + working depth of excavator; replacement volume ≈ (B + z/tanβ) × z per m; consider swelling of peat when excavated (bulk up to 1.3–1.5 with water) and its disposal (often not reusable; high water content, DepV/organic content > TOC limits).
- Timber or steel mats: 5 × 1 m hardwood mats 0.2–0.3 m, double layer on peat; steel plates 2 × 6 m (≈ 3 t); travelling sets on lifting lanes.
- Settlement of pipe in peat: weight of sand bed + ballast causes secondary compression; use geotextile-wrapped sand body and wide bed; check long-term settlement where pipe passes from peat to sand (differential – bending).

**WE-11 Soil replacement vs. ballast in a 1.5 m peat lens (DN 1000).** Option A replace: sole 2.42 m, peat base at 3.2 m → 0.8 m below sole; extra excavation (1.6 + 0.8) × 0.8 ≈ 1.9 m³/m + flatter slopes in peat (1:1.5) ≈ +5.5 m³/m; import sand ≈ 7.4 m³/m (13.3 t/m) + peat disposal 7.4 m³/m. At 14 €/t sand + 25 €/m³ disposal ≈ **€ 370/m**. Option B keep peat, geotextile + 0.2 m sand bed, set-on weights every 2.9 m (WE-9): 345/km × (€ 400 supply + € 120 placing [ANNAHME]) ≈ **€ 180/m** + bed € 25/m ≈ € 205/m. Decision: B unless the peat is too soft to support bed/plant (c_u < 8 kPa) or the client forbids ballast; check differential settlement at transitions.

## 8 Compaction and testing
- Lift thickness (loose): plate 100 kg ≤ 0.15–0.20 m; plate 400–700 kg ≤ 0.30–0.40 m; trench roller ≤ 0.30–0.40 m; 10 t vibratory roller ≤ 0.50 m (coarse).
- Target DPr: pipe zone 95–97 %, main backfill agriculture 95–97 % (BBB may cap), roads per ZTV (98–100 %), haul-road subgrade Ev2 ≥ 45 MN/m², crane/sideboom pads Ev2 ≥ 80–120 MN/m² (or plates).
- Ev2/Ev1 ≤ 2.3–2.5 plausibility; Evd ≈ 0.5 Ev2 (coarse soils, site calibration needed).
- Test frequency (orientation): pipe zone 1 test per 100–200 m and lift group; road crossings every layer per crossing side; plate load tests per 500–1,000 m² of platform.
- Wet cohesive soil: w > w_opt + 2 % → no compaction or lime 2–3 % (consent).
- Thin-wall pipes: vertical deflection ≤ 2–3 % OD (flexible steel without CML), ≤ 1–2 % with CML [verify spec]; heavy rollers only above 1.0 m cover.

## 9 Spoil balance and haul
- Bank (in place) → loose (× 1.10–1.35) → compacted (× 0.90–0.95 of bank). Surplus per metre ≈ pipe displacement (π OD²/4) + bedding imported (replaces native) + soil replacement + peat removed – crown overfill.
- Bedding volume realistic = sloped section from sole to 0.2–0.3 m above crown minus pipe area (not the ring of the Gutachten).
- Truck cycle: t = load + 2 × distance/speed + tip + manoeuvre; n_trucks = t/load_time.

**WE-12 Haul for DN 2200 surplus.** Excavator 30–35 t, 1.6 m³ bucket, fill 0.9, cycle 20 s, swell 1.20, efficiency 0.83 × 0.85: Q = 1.6 × 0.9 × 180/1.20 × 0.71 = **152 m³/h (bank)** theoretical loading of trucks. Trench digging with trimming and pipe-zone care factor 0.65 → 99 m³/h → 9 h day ≈ 890 m³ → 20 m³/m → **≈ 45 m/d per excavator**. Truck 4-axle 26 t ≈ 13.3 m³ bank: load 5.8 min, 8 km each way at 35 km/h = 27 min, tip/manoeuvre 10 min → cycle 43 min → **7–8 trucks** per loading excavator. Surplus 1.7 m³/m DN 2200 × 10 km = 17,000 m³ → 1,280 loads.

## 10 Production-rate formula (any excavator)
Q_bank/h = V_bucket × f_fill × (3600/t_cycle) / f_swell × η_time × η_org × f_task.
f_fill: sand 0.9–1.0, cohesive 0.8–0.9, stony 0.65–0.8, wet peat 0.7. t_cycle (90° swing, normal depth): 14–17 s (20 t), 17–20 s (30–35 t), 20–24 s (45–50 t); +15–25 % for deep trench (> 4 m), +20–30 % for loading on the opposite side. η_time 50/60 min; η_org 0.75–0.9; f_task trench (trimming, avoid pipes, boxes) 0.55–0.75. Calibrate with site daily reports (m/WD, m³/WD per machine) – published norms are optimistic for pipeline trenches with soil separation.
