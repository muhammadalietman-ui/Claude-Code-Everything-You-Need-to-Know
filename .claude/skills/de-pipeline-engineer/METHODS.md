# METHODS – pipeline engineering methods, formulas and worked examples (PIP)

Every calculation in a deliverable states: **inputs (with source or [ANNAHME]) → formula → result with unit → limit → margin/utilisation → status (OK / CHECK / RFI)**.
Symbols: D = outside diameter, t = wall, d = D − 2t, SMYS = specified minimum yield strength, E = 210,000 MPa, ν = 0.3, ρ_s = 7,850 kg/m³, g = 9.81 m/s².
The client's TVB/ZTV values replace the default limits given here. Defaults marked [verify] need confirmation.

---

## M1 Pipe data, joint weights and handling class

- Steel mass per m: m_s = π·(D − t)·t·ρ_s. Coating: 3LPE ≈ π·D·t_c·940 kg/m³ (t_c 3.0–4.2 mm). Internal EP lining ≈ π·d·t_l·1,400.
- Moment of inertia: I = π/64·(D⁴ − d⁴). Section modulus Z = 2I/D. Bending stiffness EI.
- Handling class by the heaviest single lift (joint, double joint, bend, valve module):
  - ≤ 8 t: excavator with vacuum lifter (30–40 t class) or a 40–60 t sideboom.
  - 8–16 t: 50–80 t excavator with vacuum lifter, or a sideboom pair.
  - > 16 t: crane or a sideboom tandem with a lift plan (HSE hold point).
- D/t: < 60 handles normally. 60–90: use spreaders and wide belts, no single-point slings, and check ovality at the supports. > 90 (DN 2200 water): use internal spiders/stulls in transport and during backfill.

**Worked example 1 – joint weights**
| Pipe | m_s (kg/m) | Coating (kg/m) | 18 m / 12 m joint | EI (kNm²) | D/t |
|---|---|---|---|---|---|
| 1016 × 16.9, L485ME, 3LPE 3.5 mm | 416.4 | 10.5 | **7.68 t** (18 m) | 1.39·10⁶ | 60 |
| 1016 × 19.5 (crossing) | 479.2 | + GRP ≈ 50 [ANNAHME] | ≈ 9.5 t (18 m) | 1.59·10⁶ | 52 |
| 2235 × 22.5 water, 3LPE 3.7 + EP 0.8 mm | 1,227.7 | 32 | **15.1 t** (12 m) | 2.01·10⁷ | 99 |
| 610 × 11.1 | 163.9 | ≈ 6 | 3.1 t (18 m) | 1.97·10⁵ | 55 |
| 1422 × 20.6 | 711.9 | ≈ 15 | 13.1 t (18 m) | 4.68·10⁶ | 69 |

Result: a DN 1000 joint is in the ≤ 8 t class. Stringing therefore uses one vacuum-lifter excavator or a 40–60 t sideboom. A DN 2200 joint needs a 70–80 t excavator with a vacuum lifter of ≥ 20 t WLL. With a dynamic factor of 1.25, 15.1 t gives 18.9 t, so a 24 t envelope leaves 21 % margin.

---

## M2 Elastic bending and field cold bends

- **Elastic bend (Elastische Verlegung):** bending stress σ_b = E·D/(2R). Limit for the construction stage: σ_b + other longitudinal stresses ≤ client allowable. The usual design limit is 0.72–0.9 SMYS combined [verify TVB]. Clients usually fix R_min (gas TSOs often ≥ 500–1,000 m).
- **Cold field bends (Kaltbiegen mit Biegemaschine):**
  - Limit: max 1.5° per pipe-diameter length for D ≥ 508 mm (NPS ≥ 20). This is the ASME B31.8 §841.2.3 convention, giving R ≈ 38 D, and many German TSO specs use **R ≥ 40 D** [verify TVB]. Liquid lines under B31.4 use ≥ 30 D.
  - Ovality after bending ≤ 2.5 % of D. No wrinkles or buckles. Gauge-plate pass through every bend.
  - Straight tangents ≥ 1.5–2.0 m at each end for the clamp and the line-up clamp. No bending within ≈ 1 D of a girth weld (gas). The longitudinal or spiral seam goes to the neutral axis (top or bottom ± 30°) [verify].
  - Max angle per joint: θ_max = (L_joint − 2·L_tangent)/D × 1.5°.
- **Factory bends:**
  - Induction bends (R 3–5 D) or Schnittkrümmer. Use them when the angle exceeds what cold bends can do in the available length, and at pits, stations and sag bends in narrow strips.
  - Lead time 12–20 weeks.
  - Thicker wall, so a wall transition (taper 1:4) is needed. That is the welding specialist's item.
- **Water DN ≥ 1600:** cold bending is not feasible. Use mitre (segment) bends from uncoated pipe (≤ 15–22.5° per cut [verify]) plus external and internal coating of the bend (often a missing LV item).

**Worked example 2 – bending limits DN 1000 gas**
- Inputs: D = 1.016 m, 18 m joint, tangents 2.0 m, 1.5°/D, R_elastic = 700 m (client).
- Cold bend: θ_max = (18 − 4)/1.016 × 1.5° = **20.7° per joint**. R = D/rad(1.5°) = 38.2 D = 38.8 m. With R = 40 D (40.6 m): θ_max = 14 m / 40.6 m = 0.345 rad = **19.7°**.
- Elastic: σ_b = 210,000 × 1.016/(2 × 700) = **152 MPa = 31.4 % SMYS** (L485). Limit 72 % SMYS → utilisation 44 %. OK.
- Number of bends: no MTO in the tender? Take one off the longitudinal sections:
  - sag/overbend at every open crossing (4 bends);
  - every trenchless pit (2);
  - every horizontal PI with an angle above what the elastic radius allows (1–2).
  - Planning benchmark: 20–35 % of joints bent in flat agricultural land with many crossings; 5–15 % in open, straight terrain.
- Production: 6–12 bends per machine-day (DN 1000). That sets the bending-crew duration.

Same rule for DN 600: 34° per joint. DN 1400: 14.8° per joint. The larger the D, the more factory bends you need.

---

## M3 Lowering-in: suspended length, stresses, sideboom count, ground pressure

**Beam model (rigid ground, end lift).** A string resting on the ground with its end lifted by h:
- touchdown distance L = (24·EI·h/w)^¼
- end force F = w·L/2
- max moment M = w·L²/8 at L/2.
This follows from M(L) = 0, y(L) = y'(L) = 0, y(0) = h. Some textbooks use (72·EI·h/w)^¼ with M = w·L²/18 for a different boundary assumption. The 24-variant is the more conservative for stress, so use it for the check and use lowering software / FE for LOD 400 [verify].

**S-curve lowering (moving lowering, Absenken im laufenden Verfahren).** The string goes from the skids (height h₁) to the trench bottom (−h₂), H = h₁ + h₂ (+ lift over the spoil):
- Suspended length L_s ≈ 2·(24·EI·(H/2)/w)^¼
- Suspended weight W = w·L_s
- Equivalent S-curve radius R ≈ L_s²/(4H) → σ_b = E·D/(2R)
- Sidebooms: n = ⌈k_share·W·DAF/(u·C(x))⌉ + 1 standby
  - k_share = 1.2 (uneven load sharing)
  - DAF = 1.1–1.25
  - u ≤ 0.75–0.80 (planned utilisation of the chart)
  - C(x) = chart capacity at the real overhang x (trench offset + half the boom-side track width + pipe radius, typically 4.5–6.5 m)
- Spacing s ≈ L_s/(n + 1). Typical s: 15–25 m (DN 600–1000) and 12–18 m for thin-wall large D (ovality).
- **ISO 8813:** rated load = 75 % of the tipping load at the rated overhang (1.22 m). Capacity falls steeply with overhang. Read the load chart at x; do not scale linearly.

**Ground pressure (input to the BBB):**
- Bare: p = m·g/(2·b·l).
- Lifting: the boom-side track carries the machine share plus the hook load × lever. Rule of thumb 2–2.5 × the bare value.
- The result decides mats, steel plates or the haul road in the lowering lane.

**Worked example 3 – lowering DN 1000 in a dewatered trench**
- Inputs:
  - w = 4.188 kN/m (coated, empty);
  - EI = 1.39·10⁶ kNm²;
  - skids 0.6 m + lift 0.5 m + trench 2.5 m → H = 3.6 m;
  - sideboom class "PL83-type": ISO 8813 tipping 77.1 t at 1.22 m → rated 57.8 t; chart capacity at x ≈ 6 m ≈ 33 % ≈ 19.1 t [ANNAHME – read the chart];
  - DAF 1.25; u = 0.8.
- Half length: (24 × 1.39·10⁶ × 1.8/4.188)^¼ = 61.5 m → **L_s = 123 m**. W = 515 kN = **52.5 t**.
- Stress, beam model: M = 4.188 × 61.5²/8 = 1,983 kNm; Z = 0.01303 m³ → σ = **152 MPa = 31.4 % SMYS** ≤ 72 % → OK (utilisation 44 %). S-curve check: R = 123²/14.4 = 1,052 m → σ = 101 MPa.
- Sidebooms: n = 1.2 × 52.5 × 1.25/(0.8 × 19.1) = 5.2 → **6 working + 1 standby = 7**. Spacing ≈ 123/7 = **17.6 m**.
- Lesson from a wet-ground DN 1000 gas lot: the tender crew had 5 sidebooms, the engineering needed 7–8. Price the lowering crew with 6–8 sidebooms for DN 1000 and 4–5 for DN 600.
- Ground pressure: 55 t machine, shoes 0.91 m × 4.2 m → bare **70.6 kPa = 7.1 N/cm²**. Lifting → ≈ 15–17 N/cm² on the boom side. That is above typical DIN 19639 limits (often 4–8 N/cm²), so plan mats or plates in the lowering lane, or get an agreed exemption (RFI).

**Large thin-wall water pipe (DN 2200):**
- Lifting stresses are small, but the forces to lift the end of a laid string are large: δ = 0.1 m needs ≈ 33 t.
- Rule: no lifting of laid strings for tie-ins. Close with a measured pup.
- Lower single joints or doubles with a vacuum lifter and weld in the trench.

---

## M4 Buoyancy control (Auftriebssicherung) – with GEO

- Uplift per m: U = (π/4)·D_c²·ρ_f·g − w_pipe (empty, construction stage).
  - D_c = outside diameter incl. coating.
  - ρ_f = 1.0 (water) to 1.1–1.2 t/m³ (peat slurry, bentonite).
- Required stabilising force: S ≥ γ·U − R_soil.
  - γ = 1.1 by default (client or EC7 UPL may require more [verify]).
  - R_soil: cover credit that GEO grants only after compacted backfill; zero in the construction stage in an open, flooded trench.
- **Set-on concrete weights (Betonreiter / Sattelgewichte):**
  - submerged weight W' = m·g·(ρ_c − ρ_f)/ρ_c, with ρ_c ≈ 2.3–2.4 t/m³ (heavy aggregate 2.8–3.2);
  - spacing a = W'/(γ·U);
  - weights per km = 1000/a.
  - Protect the coating with rock-shield or rubber pads. Place weights the same day as lowering.
- **Concrete coating (Betonummantelung):** needed concrete volume V_c = γ·U/(g·(ρ_c − ρ_f)) → D_out = √(D_c² + 4V_c/π). Typical 80–150 mm.
- **Screw anchors (Schraubanker):** pair spacing a = R_anchor,d/(γ·U). Pull-out capacity from GEO test pulls; poor in peat → use weights or deeper anchors.
- **Geotextile sandbag / soil-filled saddle bags** (e.g. pipe saddle bags): cheap where spoil is suitable; ρ_eff ≈ 1.8–2.0.
- Decision rule:
  - Lower only into a dewatered or controlled trench.
  - If the trench cannot be held dry until backfill → weights or anchors are mandatory, even where the operating-stage check needs none.

**Worked example 4 – DN 1000 gas in peat**
- Inputs: D_c = 1.023 m, w = 4.188 kN/m, weight 3.0 t dry [ANNAHME catalogue], ρ_c = 2.4, γ = 1.1.
| Medium | Buoyancy kN/m | U kN/m | γU kN/m | W' kN | Spacing a | Weights/km |
|---|---|---|---|---|---|---|
| Water ρ 1.0 | 8.06 | 3.88 | 4.26 | 17.2 | **4.0 m** | **248** |
| Peat slurry ρ 1.1 | 8.87 | 4.68 | 5.15 | 15.9 | **3.1 m** | **323** |
- Concrete coating alternative in slurry: V_c = 5.15/(9.81 × 1.3) = 0.404 m³/m → D_out = 1.249 m → **t_c ≈ 113 mm**.
- Screw anchors: with 60 kN design pull-out per pair, a = 60/5.15 = **11.6 m**.
- Lesson: on a wet-peat DN 1000 lot the LV weight quantity was 2–5 × too low against the soil-report route quantity. Always recompute from the soil-report lengths × spacing and RFI the difference.

**Worked example 5 – DN 2200 water: cover is the ballast**
- Inputs: D_c = 2.242 m, w = 12.36 kN/m. U = 38.74 − 12.36 = **26.4 kN/m**, γU = 29.0 kN/m.
- An 8 t weight gives W' = 45.8 kN → a = 1.58 m. Not practical.
- Cover credit with 1.2 m cover, γ' = 10 kN/m³: soil prism ≈ γ'·D·(H + D/2) − γ'·πD²/8 = 32.3 kN/m; × 0.9 = 29.1 kN/m ≥ 29.0 → just OK.
- Rule: for DN ≥ 1600 buoyancy is controlled by dewatering until full backfill. The risk is a dewatering failure → add pump redundancy and an emergency flooding plan (fill the pipe with water) as the backup.

---

## M5 Tie-ins and golden welds – counting and sequencing

- Tie-in (Verbindungsnaht / Einbindung) = a weld made in the trench or a head hole between strings or at crossings. Golden weld (Garantienaht) = a weld not covered by any strength test.
- **Count rule:**
  - Golden welds = number of test-section joints, unless sections are tested together or closed and re-tested
  - + connections to pre-tested crossing strings (HDD/DP) not included in the main test
  - + station tie-ins (if stations are tested separately)
  - + lot or project connections
  - + closures after cut-outs.
  - Tie-ins = number of strings − 1 per section + crossings × 2 + bends set in the trench.
  - DN 1000 open land: 1 tie-in per 150–300 m of string length. The welding specialist gives crew output.
- **Lesson:** an LV with 2 tie-in pits for a lot that needed 11 golden welds. Always count from the test-section plan and the crossing list.
- **Method per golden weld:**
  - Dry shored pit with dewatering. Check the alignment so that no lifting of laid strings is needed.
  - Cut to fit; pup ≥ 1 D or ≥ 1 m [verify TVB].
  - External clamp; low-hydrogen WPS.
  - NDT: 100 % RT + UT/PAUT + MT (welding specialist).
  - Sign-off by the expert (Sachverständiger) / client. Then FJC + holiday test, survey, backfill.
- **Thermal closure:** close at a mean temperature close to operation, or allow for ΔL = α·ΔT·L in free ends. Each 10 K on 1 km of unrestrained string = 120 mm.

---

## M6 Pressure test (Druckprüfung) – gas and water

**Gas (> 16 bar, G 463 / G 469 / client TVB / expert):**
1. Section limits by elevation: Δh_max = (p_max,low − p_min,high)/(ρ_w·g), with ρ_w·g ≈ 0.0981 bar/m.
   - p_max,low = the lower of the client's yield-based limit (e.g. 100 % SMYS hoop or the stress-test ceiling) and the fittings' and valves' test rating.
   - p_min,high = the required minimum test pressure (often ≥ 1.3–1.5 × DP for > 16 bar; stress test to near yield [verify procedure]).
   - Hoop pressure at 100 % SMYS: p_y = 2·t·SMYS/D. Use the thinnest wall in the section.
2. Volume V = π/4·d²·L. Fill rate set by the abstraction permit and the pump (300–600 m³/h). Fill behind a foam pig with a gauge plate.
3. Pressurising volume: ΔV = V·Δp·(D(1−ν²)/(E·t) + κ_w), with κ_w ≈ 4.6·10⁻⁴ MPa⁻¹ for an axially restrained buried pipe. The test pump rate sets the pressurising duration.
4. **Air check:** measure ΔV for a 1 bar step at about 30–50 % of the test pressure. If measured/theoretical > ≈ 1.06, re-pig or vent [verify procedure].
5. Temperature effect (restrained pipe): dp/dT = (β_w − 2α_s)/(D(1−ν²)/(E·t) + κ_w), with α_s = 1.2·10⁻⁵ K⁻¹. β_w depends strongly on temperature: 5 °C 0.16, 10 °C 0.88, 15 °C 1.51, 20 °C 2.07 (·10⁻⁴ K⁻¹). → Log ground and water temperature (sensors at pipe wall, 3 points per km). Stabilise ≥ 24 h before the hold.
6. Stress test: raise in steps, plot p–V, stop at the agreed deviation from linear or the ceiling. Hold (e.g. strength + tightness phases), then depressurise, dewater and discharge under permit.

**Worked example 6 – DN 1000 gas test section**
- Inputs: 1016 × 16.9, L485 (SMYS 485 MPa), DP 100 bar, section 12 km, water 10 °C.
- p_y = 2 × 16.9 × 485/1016 = **161.3 bar**.
- Case A [ANNAHME]: p_min,high = 1.5 × DP = 150 bar, ceiling 100 % SMYS → Δh_max = (161.3 − 150)/0.0981 = **115 m**. With a 2 bar gauge/temperature allowance: 95 m.
- Case B [ANNAHME]: ceiling 105 % SMYS (169.4 bar), p_min,high 152 bar → Δh_max = 177 m.
- → In flat terrain, elevation does not limit the section; section length is set by water, tie-ins and schedule. In hilly terrain, split at the high/low points.
- V = 0.7577 m³/m × 12,000 m = **9,092 m³**. Fill at 500 m³/h = **18.2 h**.
- Compliance term: D(1−ν²)/(E·t) = 2.61·10⁻⁴; + κ_w = 7.21·10⁻⁴ MPa⁻¹. ΔV to 150 bar = 9,092 × 15 × 7.21·10⁻⁴ = **98 m³**. At 4 m³/h that is ≈ 25 h of pressurising: plan a full day.
- Air check: theoretical ΔV per bar = **0.655 m³**.
- Temperature sensitivity: **0.89 bar/K at 10 °C**, 1.76 bar/K at 15 °C, 2.5 bar/K at 20 °C. Summer tests need longer stabilisation and shading of exposed parts.
- Duration per section (mob, fill, stabilise, test, dewater, gauge): **8–15 WD**. Discharge is often permit-limited (100–200 m³/h).
- Water strategy: re-use the water between adjacent sections over a cross-over. This saved ≈ 45 % of abstraction on a 4-section, ≈ 30 km lot.

**Water (DIN EN 805 / W 400-2):**
- STP:
  - with surge calculated: MDPc + 100 kPa;
  - otherwise: min(1.5 × MDPa, MDPa + 500 kPa).
- STP applies at the lowest point. At the highest point the pressure must be at least the value the procedure requires (≥ MDP) [verify clause].
- Procedures: Druckverlust (pressure-loss), Wasserzugabe (water-addition) and Kontraktionsverfahren (contraction, for PE).

**Worked example 7 – DN 2200 water main**
- MDP 16 bar, surge not calculated → STP = min(24, 21) = **21 bar** at the low point.
- Elevation difference 40 m → 21 − 3.9 = **17.1 bar** at the high point ≥ 16. OK.
- If no hydrotest is specified (very large volume), the compensating package is: 100 % volumetric NDT, holiday test, internal inspection, ovality survey, documentation. Agree it in writing (RFI).

---

## M7 Dewatering after test, drying and gauging

- **Dewatering:** foam pigs then bi-directional (bi-di) pigs with air (compressor 25–40 m³/min, 7–20 bar). Count the pig runs: ≥ 2 until no free water. Discharge through settling tanks (iron, turbidity) under the WHG permit.
- **Air drying (Lufttrocknung):**
  - Residual film after pigging 0.05–0.1 mm. Water mass M = π·d·L·δ·1,000 kg/m³.
  - Dry air at ≤ −40 °C pressure dew point. Effective pick-up 3–6 g/m³ (it falls as the line dries).
  - Air volume Q = M/pick-up. Duration = Q/flow (dryer sets 3,000–10,000 Nm³/h).
  - Acceptance: dew point ≤ −20 °C at atmospheric pressure at the outlet, stable over a 24 h soak [verify TVB; H2 lines may need lower].
  - Then fill with dry air or nitrogen at a slight overpressure.
- **Vacuum drying:** pump down to below the water-vapour pressure at the pipe temperature (12.3 mbar at 10 °C). Hold until pressure rise ≤ limit. Final pressure ≈ 1 mbar ≈ −20 °C dew point. Slower to start, good where dry air is not available.
- **Gauge plate (Kaliberplatte):** aluminium plate on the fill pig. Diameter = **95 % of the smallest ID** in the section [verify TVB; range 92.5–97 %]. A plate that is damaged or bent = locate and dig up the dent.
- **Calliper / geometry pig (Messmolch, electronic multi-channel):**
  - Detects dents ≥ about 0.5–1 % D; acceptance often ≤ 2 % D [verify].
  - Runs at 0.5–2 m/s, water- or air-propelled, launcher and receiver temporary.
  - Report: quick look 24–48 h, final 2–4 weeks.
  - Plan an excavation allowance (e.g. 1 dig per 10 km).

**Worked example 8 – drying a 12 km DN 1000 section**
- Area = π × 0.9822 × 12,000 = 37,028 m². Film 0.08 mm [ANNAHME] → **2,962 kg** of water.
- Pick-up 4.5 g/m³ → 658,000 m³ air. At 6,000 m³/h → 110 h = **4.6 d**, plus 1 d swabbing pigs and 1 d soak/verification ≈ **6.6 d**.
- Gauge plate: smallest ID 977 mm (19.5 mm wall) → plate **928 mm** (95 %).
- Lesson: on a ≈ 30 km lot drying started 10 days before the contractual completion → drying is a completion-critical activity. Dry section pairs as soon as each is tested, with 2 dryer sets.

---

## M8 Field-joint coating (FJC) and holiday test – PIP scope

- Area per joint:
  - blast area = π·D·(2·cut-back + 2 × 50 mm overlap);
  - sleeve area = π·D_c·b_sleeve, with b = cut-back × 2 + 2 × overlap (≥ 50–100 mm on 3LPE) + weld width.
- Process: Sa 2½ blast (DIN EN ISO 8501-1), profile 50–100 µm → preheat (induction) to the product value → epoxy primer (3-layer sleeve) → shrink → visual check, peel test 1/x joints → holiday test.
- **Holiday test (Porenprüfung):** DC test at 5 kV/mm + 5 kV, max 25 kV for PE-based systems [verify DIN EN ISO 21809-3 / product data]. Test the whole string immediately before lowering and repair (PE repair stick / patch, PU liquid).
- **GRP-armoured pipe for trenchless drives:** GRP over the sleeve (≈ 10–15 mm), cure time, then the client's electrolytic (wet-sponge) test. External specialist; book ≥ 48 h ahead.
- Climate: surface ≥ dew point + 3 K, RH ≤ 85 %, shelter in rain.

**Worked example 9 – DN 1000 sleeve demand and cost driver**
- Blast area per joint = π × 1.016 × (0.30 + 0.10) = **1.28 m²**. Sleeve 0.55 m wide on D_c 1.03 → **1.78 m²**.
- 1,700 joints (≈ 30 km of 18 m joints) → 3,030 m² of sleeve and 2,180 m² of blasting.
- Output 12–20 sleeves per unit-day → 2 units behind a 25 weld/d firing line.
- Lesson: the LV carried only 50–120 m² of "coating with material" (repair items) while the base item hid the FJC. Decide early whether FJC is supply-and-apply by a subcontractor.

---

## M9 Cathodic protection and AC – what PIP must deliver (CAB owns design)

- PIP delivers:
  - coating type and area per section;
  - isolating joint and flange positions;
  - test-post (Messstelle) positions with cable connection method (pin brazing / stud welding, client rule);
  - casing contacts to avoid;
  - temporary CP needs during construction (long open strings);
  - AC mitigation earthing positions agreed with CAB.
- **Current-injection test (Stromeinspeiseversuch):** coating resistance R_u = ΔU_on-off·A/ΔI. The client target for 3LPE is often ≥ 10⁸ Ω·m² [verify].

**Worked example 10 – coating quality check after backfill**
- Section 7 km DN 1000 → A = π × 1.016 × 7,000 = 22,343 m². Measured ΔI = 0.05 mA, ΔU = 0.25 V.
- R_u = 0.25 × 22,343/5·10⁻⁵ = **1.1·10⁸ Ω·m²** ≥ 10⁸ → OK (margin 12 %). If it fails: DCVG/ACVG survey, find holidays, dig and repair. Plan 1–3 digs per 10 km.

---

## M10 Pipe yard and stringing logistics

- Yard area = joints in stock × footprint/layers + aisles, bending area, crane path.
  - Footprint per joint ≈ (D + 0.1 m spacing) × L.
  - Layers: DN 1000 3LPE max 3–4 rows with sand-filled/PE-padded berms [verify client yard rule].
- Topsoil stripping and gravel = yard area + access. In the lesson case the area actually stripped was ≈ 15 × the LV quantity.
- Transport:
  - Public roads: DN 1000 18 m = 2–3 joints per truck (40 t gross, length permit). DN 2200 12 m = 1 joint per trailer.
  - Strip: tracked carrier or low-pressure tyres to meet the BBB.
- Stringing: joints on skids (timber or sandbag) ≥ 0.3–0.5 m high, 2 per joint, at ¼ L from each end. Wedge against rolling. Stagger at turns. No stringing in breeding-season exclusion areas (ENV).

**Worked example 11 – yard sizing**
- 1,700 joints, 60 % in stock = 1,020. Footprint 1.12 × 18 = 20.2 m² per joint.
- 3 layers → 6,870 m². × 1.9 for aisles, bending and crane → **≈ 13,050 m²**.
- Bending area 30 × 60 m per machine. Topsoil stripping = yard + access ≈ 14,000–30,000 m² depending on shape.

---

## M11 Crew hours per metre – calibration method

1. Build bottom-up by activity: crew persons × days, where days = quantity/rate.
2. Add tie-ins, golden welds, test assistance, bends, weights, repairs and standby.
3. Compare MH/m against benchmarks (PRODUCTION_RATES §6) and any site evidence. Deviation > 25 % → explain or adjust.
4. Lesson: a DN 1000 gas lot in wet peat used **≈ 3.4 MH/m** of own pipeline labour (incl. tie-ins), against a tender recipe of 1.75 MH/m. The whole JV direct + subcontract hours were **≈ 18 MH/m** for all trades. A low first estimate is usually missing tie-ins, standby and the wet-ground lowering crew.

**Worked example 12 – tie-in crew demand**
- Section 5 km DN 1000, string length 200 m → 24 strings → 23 tie-ins + 6 crossing tie-ins + 2 golden welds = 31 in-trench welds.
- Crew output 1.8/d dry, 1.3/d wet pit (welding specialist) → 17–24 crew-days. If the section window is 30 WD → 1 crew is enough. If tie-ins must follow lowering within 5 days to free the dewatering → 2 crews.
