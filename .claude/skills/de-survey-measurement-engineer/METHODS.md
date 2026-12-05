# METHODS – Quantity take-off, measurement and survey (SUR)

Conventions: D = pipe outside diameter (m), t = wall (m), ID = D − 2t, L = length (m), h = trench depth (m), b = trench bottom width (m), m = slope ratio horizontal:vertical (45° → m = 1.0; 60° → 0.577). Mark every non-documented input [ANNAHME]. Values are typical, the contract governs.

## 1 Building the chainage model (basis of every take-off)
1. Axis: CAD/GIS polyline (preferred) or digitised from georeferenced route sheets (≥ 4 GCP/sheet, affine or 2nd-order, RMS ≤ 1 m at 1:1,000; check total vs printed chainage, tolerance 0.5 %).
2. Terrain: DGM1 (state LiDAR, 1 m grid, σz ≈ 0.15 m [verify per Land]) for tender; own drone/RTK Urgelände (σz 2–5 cm) for execution and billing.
3. Profile: design crown/invert from longitudinal section; if missing, terrain − (cover + D) with special depths at crossings (register).
4. Segment table: split at every change of trench type, HB layer, groundwater, crossing, haul-road type, strip width, land use, sheet number. Columns: from_km, to_km, L_2D, z_terrain, z_crown, cover, h, Regelquerschnitt, slope/shoring, HB layer depths, GW depth, dewatering type, road type, strip width, land use.
5. Every quantity = Σ over segments; keep the table in `SUR_calcs.xlsx` (inputs yellow).

## 2 Trench and earthworks volumes (per Homogenbereich and depth class)
- Bottom width (DIN 4124, check contract Regelquerschnitt): sloped β ≤ 60°: b = D + 0.40 m; supported/steep: D ≤ 0.80 → D + 0.70; 0.80 < D ≤ 1.40 → D + 0.85; D > 1.40 → D + 1.00 [verify table]. Many operator RQs fix b (e.g. D + 0.6–1.0 m) – use theirs.
- Depth h = cover + D + bedding (0.10–0.20 m) measured from the level the LV defines (original ground or stripped level – check! topsoil 0.2–0.4 m is often a separate item).
- Width at depth z below top: w(z) = b + 2m(h − z). Area between depths z1 < z2: A = [w(z1) + w(z2)]/2 × (z2 − z1).
- Volume per HB i along the route: V_i = Σ_segments A_i × L (average-end-area between cross-sections where they vary: V = Σ (A_k + A_k+1)/2 × Δs, REB cross-section method). DTM-based alternative: TIN prism volume (REB-VB 22.013).
- Depth classes (Tiefenstufen, e.g. ≤ 1.75 / ≤ 2.50 / ≤ 4.0 m): assign the **whole** segment volume by its max or by layer per LV text – read the long text, it differs.
- Backfill: V_backfill = V_trench − pipe displacement (π/4 D²) − pipe-zone material (if separate item); pipe zone (Leitungszone) = bedding + D + 0.20–0.30 m over crown.
- Spoil balance: surplus = displacement + imported bedding/pipe-zone material + soil exchange; swell factors 1.10–1.30 for haul (GEO).
- Soil exchange (peat): V = L × A between design sole and replacement base; measured by joint levelling before refill (hidden work).

## 3 Lengths, geodesy and scale
- 3D length: L_3D = Σ √(ΔL² + Δz²). Flat land factor 1.0003–1.002; hilly 1.002–1.01. Deepened crossings add 2 × (√(l_t² + Δh²) − l_t) each (l_t transition length).
- UTM grid scale: k = k0 × (1 + E'²/(2R²)), k0 = 0.9996, E' = E − 500,000 m, R ≈ 6,381 km; height reduction × (1 − H/R). Ground length = grid length / (k × (1 − H/R)). In zone 32N near the central meridian (9° E) grid lengths are ~400 ppm (0.04 %) **shorter** than ground. LV metres and payment are ground lengths unless the contract says otherwise → never bill grid distances from GIS without correction.
- Heights: NHN (DHHN2016) = ellipsoidal h − quasigeoid ζ (GCG2016). Never mix DHHN92 and DHHN2016 (differences of a few cm, regionally more) – tag every height with datum and epoch.
- Chainage: keep design stationing as the master key; as-built chainage is projected onto the design axis (offset reported separately).

## 4 Pipe MTO (free-issue or contractor-supplied)
- Pipe length to order/issue = L_3D + crossing extra lengths + bends (arc − chord ≈ 0) + tie-in cut-offs (2 × 1.0–2.0 m per tie-in) + test heads (2 × 2–4 m per test section, often re-used) + golden-weld pups + waste 0.2–0.5 % (cutting for bevels, damaged ends) + spare (operator rule, 0.5–1 %).
- Joints: n = ⌈L_issue / L_joint⌉ (L_joint DSAW 11.5–18.3 m, typical average 17.5–18.0 m; check mill tally). Welds ≈ joints − 1 + tie-in welds + pups + crossings (pre-fabricated strings).
- Cold field bends: count from horizontal and vertical IPs: n_bends = Σ ⌈θ_IP / θ_max⌉; θ_max typically 1.0–1.5° per pipe diameter length of bend zone for D ≥ 900 (machine and wall dependent) [verify with PIP]; each bend joint keeps ~2 m straight tangent ends. Elastic bending only where R ≥ ~500–1,000 D [verify PIP]. Induction bends (hot bends, 3D/5D) per IP > field-bend capability – free-issue item, count per drawing.
- Weight: m = π (D − t) t × 7,850 kg/m³ (+ coating: 3LPE ≈ 8–15 kg/m at DN 1000; concrete coating per spec).
- Pipe tally reconciliation monthly: issued − laid − cut-offs − returned = 0 ± 0.1 %.

## 5 Other families (formula and rule)
| Family | Formula | Rule traps |
|---|---|---|
| Sheet piles | A = perimeter (or wall length) × pile length (driven) **or** × visible height (+0.2 m) | driven vs visible can differ ×1.5–2.0; per m² wall or per t steel; extraction included? |
| Trench shoring (boxes) | A = 2 × L × h (both faces) or L | per m trench vs m² face |
| Dewatering | drains lfm; wells St or well-m; wellpoints St or per m trench; operation d per plant = Σ section durations (schedule) ; discharge m | days counted per plant not per site; standby days |
| Haul roads | m per type × once per section; m² special areas; build + remove + Vorhaltung d | road counted once though used by several crews |
| Topsoil/strip | A_strip = width × L − exclusions; V_topsoil = A × d | yards and pits are extra areas |
| Reinstatement | m² per land use = strip area actually used (survey) | overtakes outside strip |
| Crossings | m between PPA/PPE (product pipe start/end) per method; pits St | per pit vs per drive; EVP overlap |
| Weights/anchors | n = L_buoyant / spacing; spacing = W_sub / (γ_b·F_b − G_pipe) | GEO owns design; SUR counts and lists positions |
| Test sections | V_fill = π/4 ID² × L (+1–3 % for fittings, test heads, pigging) | per section m tested vs m route |
| Ducts | m route × number of ducts (if per duct) + handhole tails | unit per route vs per duct |
| Time items | d/Wo/Mon from the schedule × number of units | LV days vs method duration |

## 6 LV deviation analysis and VOB/B §2(3) economics
1. Δq = q_eng − q_LV; Δ% = Δq / q_LV; ΔV = Δq × EP_est. Flag |Δ%| ≥ 10 % and items with ΔV ≥ €25 k.
2. **Mehrmenge (> 110 %)**: q_LV × 1.10 at bid EP; excess at new EP = actual required cost + reasonable surcharges (BGH VII ZR 34/18) if either party demands it. Works both ways: the client can demand a **lower** EP when the excess no longer carries fixed cost. Value of the excess to contractor = (EP_new − cost) × q_excess.
3. **Mindermenge (< 90 %)**: EP increase on executed quantity to recover fixed cost shares (BGK, AGK, W&G allocated in the EP) for the missing quantity, offset by Mehrmengen/new items elsewhere (Ausgleichsberechnung). ΔEP = (fixed share per unit × (q_LV − q_exec)) / q_exec [verify method with LAW – commentary differs on whether the first 10 % is included].
4. Evaluation vs turnover: award is on Σ EP × q_LV; turnover is Σ EP × q_exec. Expected turnover margin = Σ (EP − c) × q_eng. SUR provides q_eng and confidence; EST decides allocation. Exclusion risk (X ZB 7/04, X ZR 100/16) if prices are shifted between items without technical reason.
5. Report: table sorted by |ΔV|, with direction, confidence, rule ambiguity, RFI number.

## 7 Survey accuracy and the 95 % rule
- Combine independent errors: σ = √(Σ σ_i²). One-sided 95 %: k = 1.645; two-sided: 1.96.
- Depth of cover: cover = z_terrain − z_crown. σ_cover = √(σ_terrain² + σ_crown²). Accept "cover ≥ c_min" only if measured cover ≥ c_min + 1.645 σ_cover; else re-measure with levelling/tape or report.
- Typical σ: RTK on pipe crown 2–3 cm (h) ; NHN via GCG2016 3–6 cm ; total station 0.5–1 cm ; drone photogrammetry with GCP 2–4 cm ; UAV-LiDAR open ground < 2.5 cm, in crops/grass 5–15 cm (filter!) ; DGM1 10–20 cm.
- DTM volumes: random error averages out; **systematic bias** does not: V_bias = A × δz. Control with ≥ 5 check points per flight block, report mean and RMS.

## 8 Joint measurement (VOB/B §14(2)) procedure
1. Aufmaßplan agreed at kick-off: per OZ family unit, method, evidence, who, frequency, hold point, template (REB 23.003 / X31).
2. Request joint measurement in writing ≥ 2 working days before covering hidden work; if the client does not attend, measure with photos + GNSS + witness, send the sheet the same day ("einseitiges Aufmaß", reversal of burden of proof weakened for client).
3. Sign sheets daily/weekly; disputes noted on the sheet, not in emails only.
4. Weekly X31 export to client; monthly reconciliation LV vs Aufmaß vs MTO vs schedule progress (§2(3) watch list).
5. Stundenlohn: daily lists to the client within the contract period; signed lists are evidence only of hours, not of entitlement.

## 9 Survey crew sizing
- Workload per spread per day = setting-out (axis/strip/pits) + as-built points (crown per joint, welds, bends, fittings, weights, ducts couplers, crossings, CP posts, markers) + Aufmaß shots (hidden works) + checks.
- Crews = Σ workload / crew capacity (PRODUCTION_RATES), rounded up; ≥ 1 as-built rover per lowering crew when lowering > 400 m/day; backlog limit 1 working day (open trench).
- Office: 1 Aufmaß/billing engineer per ~€30–50 M turnover or per 2 spreads; 1 CAD/GIS per 2–3 field crews.

## 10 Worked examples (DN 600–2400)
**WE-1 Trench volume per Homogenbereich – DN 1000, sloped trench.** Inputs: D = 1.016 m, cover 1.20 m, bedding 0.15 m, topsoil 0.30 m stripped separately (trench measured from stripped level), slope 45° (m = 1.0), sloped → b = D + 0.40 = 1.416 m. h = 1.20 + 1.016 + 0.15 = 2.366 m. Top width = 1.416 + 2 × 2.366 = 6.148 m. A = (1.416 + 6.148)/2 × 2.366 = **8.95 m²/m**. HB-1 (0–1.0 m): A1 = (6.148 + 4.148)/2 × 1.0 = 5.15 m²/m; HB-2 (1.0–2.366 m): A2 = 3.80 m²/m. Per km: HB-1 5,148 m³, HB-2 3,800 m³. Sensitivity: slope 60° (m = 0.577) gives 6.60 m²/m (**−26 %**) → the billing profile (theoretical RQ vs actual) is worth more than any other earthworks decision; RFI if the LV is silent. Pipe zone sand (bedding to 0.30 m over crown): gross 4.23 m²/m − pipe 0.81 = 3.41 m²/m; backfill above zone 4.72 m²/m.

**WE-2 Pipe issue length, joints, welds, weight – DN 1000 × 16.9.** L_2D 25,000 m; profile factor 1.0012 → 25,030 m; 12 deepened crossings (Δh 2.5 m, transitions 20 m) add 12 × 0.31 = 3.7 m; 8 tie-ins × 2 × 1.5 m = 24 m; 4 test sections × 2 × 3 m test heads = 24 m; waste 0.3 % = 75 m → **L_issue ≈ 25,157 m (+0.63 % on 2D)**. Joints at 17.8 m: 1,414; welds ≈ 1,414 − 1 + 8 = **1,421** (+ crossing strings). Mass: π × (1.016 − 0.0169) × 0.0169 × 7,850 = 416.4 kg/m + 3LPE ~12 kg/m = 428 kg/m → **10,780 t**. Margin: carry 0.5 % spare; reconcile with mill tally.

**WE-3 UTM grid vs ground length.** Route 29.4 km at mean H = 50 m, zone 32N. At E = 500,000 (central meridian): k = 0.9996, height factor 0.99999216 → combined 0.999592; grid length = 29,400 × 0.999592 = 29,388 m → **12.0 m short**. At E = 440,000: k = 0.999644 → 10.7 m short; at E = 650,000: k = 0.999876 → 3.9 m short. At a main-laying EP of €1,500–3,000/m, 12 m = €18–36 k under-billing if GIS grid lengths are used. Rule: billing lengths = ground (or contract-defined) length; document the correction.

**WE-4 Pressure-test fill volume.** DN 1000 × 16.9: ID = 0.9822 m, A = 0.7577 m² → 757.7 m³/km. Section 12.5 km → 9,471 m³; + 2 % for test heads/fittings/pig launches → **≈ 9,660 m³**; filling at 300 m³/h → 32 h pumping. DN 2200 × 22: ID = 2.156 m, A = 3.651 m² → 3,651 m³/km (4.8 × DN 1000). Hand to PIP/ENV for water source and discharge permits.

**WE-5 Mindermenge §2(3) Nr. 3 – sheet piles.** LV 10,000 m², EP €90/m² containing fixed share €12/m² (site-related) + AGK/W&G €7/m²; executed 7,500 m² (75 %). Shortfall recovery = 2,500 × €19 = €47,500 → new EP = 90 + 47,500 / 7,500 = **€96.33/m²**, unless Mehrmengen elsewhere already recover the fixed costs (Ausgleich). Evidence needed: Urkalkulation/EFB shares. [verify method with LAW]

**WE-6 Mehrmenge §2(3) Nr. 2 – auger bores.** LV 180 m, executed 333 m, bid EP €3,900/m. 198 m (110 %) at EP; 135 m excess at actual cost + surcharges. If actual direct cost is €3,100/m and reasonable surcharges 18 % → €3,658/m: the client can demand the reduction → 135 × (3,900 − 3,658) = **€32.7 k less** than "EP × qty". Lesson: under-measured LV items are not a windfall; plan the price on true cost.

**WE-7 Sheet-pile measurement rule spread – crossing pit 12 × 5 m.** Perimeter 34 m, excavation 4.5 m, embedment 4.5 m → pile length 9.0 m. Driven area 34 × 9.0 = **306 m²**; visible area to 0.20 m above ground 34 × 4.7 = **160 m²** (factor 1.9). Price and quantity must use the same rule; RFI if the LV is ambiguous.

**WE-8 Depth-of-cover acceptance with uncertainty.** Required cover 1.00 m. Crown by RTK σ = 3 cm; terrain from drone DTM σ = 4 cm → σ_cover = 5 cm; 95 % one-sided margin = 1.645 × 5 = 8.2 cm → accept without further check only if measured cover ≥ **1.08 m**. Measured 1.05 m → re-measure by levelling/tape on site before backfill; if confirmed < 1.00 → NCR to PIP/GEO (lower or add protection slab).

**WE-9 Drone DTM bias on topsoil volume.** Strip 40 m × 1,000 m = 40,000 m², topsoil 0.30 m = 12,000 m³. Systematic height bias +2 cm (poor GCP) → 800 m³ = **6.7 %** of the volume per km. Control: GCP every 150–250 m along the corridor, ≥ 5 independent check points per block, accept if mean |Δz| ≤ 1.5 cm and RMS ≤ 3 cm.

**WE-10 Buoyancy weight count (count only – design by GEO).** DN 1000: displacement 0.811 m³/m → F_b = 8.11 kN/m (fresh water); pipe incl. coating 4.20 kN/m; required with γ = 1.10: 1.10 × 8.11 − 4.20 = 4.72 kN/m. Saddle weight 4.0 t in air, concrete 2.4 t/m³ → submerged 4.0 × (1 − 1/2.4) × 9.81 = 22.9 kN → spacing 4.85 m → **206 weights/km** of buoyant section. A 254-weight LV item covers only ~1.2 km of buoyant trench → compare with the GEO buoyancy length and flag.

**WE-11 Survey crew sizing and cost – 30 km DN 1000, two spreads, 14 months.** Lowering 500 m/day/spread → as-built points per spread-day: 28 joints × 2 (crown + weld) + 10 bends/fittings/weights + 15 duct/cable features + 10 hidden-work shots ≈ **90 points** → 1 two-person GNSS crew (capacity 150–250 points/day incl. travel) per spread. Setting-out/Urgelände: 1 crew + drone NU for 3 months. Aufmaß engineer 15 months, CAD/GIS 14 months. Cost (rates from PRODUCTION_RATES, [ANNAHME]): 2 crews × 2 pers × 14 mo × 21 d × 10 h = 11,760 h × €62 = €729 k; setting-out crew 3 mo × 2 × 210 h × €62 = €78 k; Aufmaß eng 15 × 190 h × €85 = €242 k; CAD/GIS 14 × 175 h × €70 = €172 k; drone/LiDAR 30 km × €1,200/km × 3 flights = €108 k; kit 3 rovers + 1 TS + software 14 mo × €2.5 k = €35 k; vehicles 3 × 14 × €1.5 k = €63 k → **≈ €1.43 M ≈ €48 k/km** (1.0–1.6 % of a €90–100 M lot). Compare with BGK line; under-resourcing shows up as open trench and lost Aufmaß.

**WE-12 Dewatering operation days vs LV.** Closed dewatering 20 km in 4 sections; each section open (wells running) 45–60 working days from first excavation to backfill; 3 treatment plants run in parallel per active section → plant-days = Σ sections × days × plants ≈ 4 × 55 × 3 = **660 d** vs LV 240 d (+175 %). Hand to EST (§2(3) upside only at actual cost) and PLN (duration driver).
