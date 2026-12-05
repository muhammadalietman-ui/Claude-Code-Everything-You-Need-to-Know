# METHODS – HSE engineering methods with formulas and worked examples

Units: t (tonne force treated as mass × g implicitly), m, kPa, min. Every result states inputs, formula, result, margin and decision. Values marked [ANNAHME] must be replaced by project data (load chart, survey, operator instruction) before LOD 400.

## M1 Risk assessment (Gefährdungsbeurteilung, ArbSchG § 5) – the scoring method
- Per activity (schedule activity id) list hazards with the 11 GBU hazard families (mechanical, electrical, hazardous substances, fire/explosion, thermal, physical, psychological, work environment, physical load, biological, other).
- Risk R = P × S on 1–5 scales (P likelihood, S severity: 5 = fatality/multiple). R ≥ 15 = "not acceptable, stop", 8–14 = "controls + hold point", ≤ 6 = "standard controls".
- Controls in **STOP** order (Substitution, Technical, Organisational, Personal). Record residual R after controls; residual ≥ 10 needs a named hold point (permit, inspection, release).
- Activities that always carry a hold point: work near live gas/oil lines, near HV lines, lifting > 10 t or tandem, entry into pits > 5 m / confined spaces, hot work on or near gas-carrying parts, UXO-suspect ground intervention, radiography, pressure testing, night work near traffic.

## M2 Lifting – sideboom, excavator in lifting mode, vacuum lifter, tandem
**Pipe weight per metre**: w = π·(D − t)·t·ρ_steel + coating + lining
- ρ_steel 7,850 kg/m³; 3LPE ≈ 3–4 mm × 940 kg/m³; cement-mortar lining (water) ρ ≈ 2,300 kg/m³; concrete weight coating (CWC) ρ ≈ 2,400–3,040 kg/m³.
**Hook load**: Q = W_pipe + W_lifter + W_rigging ; design load Q_d = Q × φ_dyn (φ_dyn = 1.1 sidebooms/excavators at slow travel; 1.2 for travel over uneven ground [ANNAHME practice]).
**Utilisation**: U = Q_d / C(r) where C(r) = rated capacity from the manufacturer chart at the actual overhang/radius (ISO 8813 for pipelayers; EN 474-5 chart for excavators). Limits: single lift U ≤ 85 % (company rule, [ANNAHME]); tandem/multiple U ≤ 75 % each; lift with travel U ≤ 75 %; any U > 90 % = complex lift with engineered lift plan.
**Tandem load split** (two lifting points a, b, span L = x_b − x_a, CG at x_g): R_b = W·(x_g − x_a)/L ; R_a = W − R_b. Always add CG uncertainty ±0.5 m.
**Ground**: track pressure p = (G_machine + Q)/(2·b·l_eff); for the load-side track under sideboom lift assume ≥ 70 % of total on that track. Compare with soil/mats (Bodenschutz, Lastverteilung) and with the surcharge allowance over a parallel live pipeline.
**Wind**: stop lifting of pipe joints at mean wind ≥ 10–13 m/s or per manufacturer (vacuum lifters often 10 m/s) [verify chart]; gusts govern for long joints (sail area D × L).

### Worked example 1 – DN 1000 joint with vacuum lifter on a 45–50 t excavator
- Inputs: D = 1.016 m, t = 16.9 mm, L = 18 m, 3LPE 3.2 mm; vacuum lifter 1.2 t [ANNAHME], rigging 0.05 t; chart capacity over side at r = 7.5 m: 11.5 t; at r = 6.0 m: 15.0 t [ANNAHME chart].
- w_steel = π·(1.016 − 0.0169)·0.0169·7,850 = **416.4 kg/m**; w_PE = π·1.0192·0.0032·940 = 9.6 kg/m → **426 kg/m**; W = 18 × 0.426 = **7.67 t**.
- Q = 7.67 + 1.2 + 0.05 = 8.92 t; Q_d = 8.92 × 1.1 = **9.81 t**.
- U(7.5 m) = 9.81 / 11.5 = **85 %** → at the limit, rejected for stringing with travel. U(6.0 m) = 9.81/15.0 = **65 %** → OK, margin 5.19 t.
- Decision: stringing lift plan fixes the radius ≤ 6.0 m (pipe set down close to the machine track), no travel with suspended joint > 0.5 m above ground.

### Worked example 2 – tandem lift of a DN 2200 joint with two sidebooms
- Inputs: OD 2.20 m, t = 22 mm, cement-mortar lining 15 mm, PE 3.5 mm, L = 12 m; lifting belts at x = 2.0 m and 10.0 m; CG uncertainty +0.5 m towards b (x_g = 6.5 m); belt + spreader 0.25 t per machine; φ_dyn 1.1; chart capacity at 3.5 m overhang 20.0 t [ANNAHME chart].
- w = 1,181.6 (steel) + 232.0 (CML: π·2.141·0.015·2,300) + 22.8 (PE) = **1,436 kg/m**; W = **17.2 t**.
- R_b = 17.2 × (6.5 − 2.0)/8.0 = **9.68 t**; R_a = 7.52 t.
- Q_d,b = (9.68 + 0.25) × 1.1 = **10.92 t**; U = 10.92/20.0 = **54.6 %** ≤ 75 % → OK; margin to 75 % limit = 15.0 − 10.92 = **4.08 t**.
- Exclusion radius = boom length + half joint swing (≥ L/2 + 2 m = 8 m). One appointed signaller, radio, no one in trench under the load.

## M3 Excavations and trenches (DIN 4124, DGUV R 101-604, DGUV I 201-052)
- Unshored depth limits: ≤ 1.25 m vertical; 1.25–1.75 m with slope above 1.25 m; > 1.75 m: slope or shoring.
- Slope without calculation (no surcharge beyond rules, no groundwater flow out of the face): β ≤ 45° non-cohesive and soft cohesive, ≤ 60° stiff cohesive, ≤ 80° rock. Peat, saturated fine sand, flowing water, depth > 5 m, or surcharge → calculation (DIN 4084) by GEO.
- Edge rules: 0.60 m load-free protective strip; plant and vehicles ≤ 12 t at ≥ 1.0 m, > 12–40 t at ≥ 2.0 m from the slope crest; heavier machines (sidebooms 50–100 t) → stability proof or shoring.
- Top width B = b + 2·h/tan β ; spoil heap toe ≥ 0.6 m from crest; spoil height adds surcharge q = γ·h_spoil (γ ≈ 16–18 kN/m³ loose).
- Access/egress: ladders projecting 1.0 m above edge, at intervals so that walking distance in the trench ≤ 20 m [verify against DGUV R 101-604]; stairs towers for pits > 5 m.
- Daily inspection by Aufsichtführender before entry and after rain/frost/vibration; record.

### Worked example 3 – unshored DN 1000 trench next to a sideboom
- Inputs: depth h = 2.5 m, bottom width b = 2.0 m [ANNAHME: OD + 2 × 0.5 m], medium-dense sand above groundwater (dewatered), β = 45°; sideboom 70 t, track edge planned 1.5 m from crest.
- B = 2.0 + 2·2.5/tan45° = **7.0 m**.
- Sideboom 70 t > 40 t → DIN 4124 standard distance does not cover it → either (a) stability proof DIN 4084 with surcharge from the load-side track, or (b) increase distance. Rule of thumb used for tender: keep track edge ≥ h = 2.5 m from crest unless GEO proves less [ANNAHME].
- Decision: working-strip layout must show 7.0 m trench + 2.5 m track offset + machine width; if strip is too narrow → trench box or steeper shored trench (GEO), raise clash.

## M4 Live high-pressure gas lines – crossing, parallel works, hand-excavation zones
- Inputs from operator: position (located by hand/vacuum excavation, not only drawings), cover, DN, wall, MOP, protection strip width, permitted surcharge or SLW class, written instruction ("Schutzanweisung"), permit and supervisor presence.
- Zones (typical operator practice, confirm per instruction): protection strip (2–10 m each side) – no storage of spoil/material, no plant parking; ≤ 1.0 m (often 2.0 m) from pipe – hand/vacuum excavation only; plant crossings only at agreed points on load-distribution mats/plates.
- Surcharge at pipe crown (Boussinesq-type 2:1 spread for screening): σ_z = P / ((a + z)·(b + z)) for a contact area a × b at depth z; compare with allowance (e.g. SLW 60 equivalent) or operator limit. If ratio > 1.0 → mats/bridges or route change.
- Spoil windrow over a parallel line: q = γ_loose · h_spoil; with 2:1 spread negligible change → treat as direct surcharge.
- Excavation next to live line: exposure length limits (unsupported span) per operator; support with sand bags/cradles; coating inspection; backfill under supervision.

### Worked example 4 – plant crossing over a parallel live DN 1200 gas line
- Inputs: sideboom 90 t + 7.7 t joint, two tracks 0.91 m × 4.5 m each [ANNAHME], 70 % on load-side track; cover z = 1.0 m; operator allowance = SLW 60 reference 21.4 kPa [ANNAHME as in operator letter].
- P_track = 0.70 × (90 + 7.7) × 9.81 = **671 kN**; σ_z = 671 / ((0.91 + 1.0)·(4.5 + 1.0)) = 671/10.5 = **63.9 kPa** on bare soil → ratio 3.0 → **not allowed**.
- With 6 × 6 m double mats (area A = 6 × 6, load spread from mat area): σ_z = (90 + 7.7)·9.81 / ((6 + 1.0)·(6 + 1.0)) = 958/49 = **19.6 kPa** → ratio 0.92 → OK, margin 1.8 kPa.
- Decision: crossing points only on double mats, marked, watcher present, number of points = number of access needs (typically 1 per 1–1.5 km of parallel route + each pipe yard) → new LV item or BGK.

## M5 Overhead power lines (DIN VDE 0105-100)
- Danger-zone distance s_VDE: ≤ 1 kV 1.0 m; 1–110 kV 3.0 m; 110–220 kV 4.0 m; 220–380 kV 5.0 m; unknown 5.0 m.
- Permitted machine height: H_perm = h_measured − Δsag(T_max, ice) − s_VDE − s_swing (≥ 1.0 m for loads/booms) [ANNAHME margin].
- Height-limiter zone width W = 2·(e_outer phase + s_VDE + s_swing,horizontal).
- Measure conductor height at the crossing (survey, at known temperature), ask the grid operator for sag at 80 °C and for switching-off windows.

### Worked example 5 – 110 kV crossing
- Inputs: lowest conductor 10.5 m measured at 15 °C; Δsag to max. operating temperature 1.0 m [ANNAHME, grid operator to confirm]; s_VDE = 3.0 m; s_swing = 1.0 m; outer phase offset 4.0 m; horizontal swing 2.0 m.
- H_perm = 10.5 − 1.0 − 3.0 − 1.0 = **5.5 m**. W = 2·(4.0 + 3.0 + 2.0) = **18 m** (goalposts at ≥ 9 m each side of the axis, plus run-in).
- Sideboom boom tip in lowering geometry ≈ 7.0 m → **prohibited**; excavator with height limiter set ≤ 5.5 m OK; pipe string lowered "span-through" (pipeline engineer checks bending stress).
- Decision: goalposts + signs + height limiter check in daily plant inspection; switching-off request only if span-through impossible (lead time 8–16 weeks [ANNAHME]).

## M6 Explosion protection at tie-ins, hot taps, venting, peat (GefStoffV, TRGS 720–723, DGUV I 203-090, DVGW G 452-1)
- Method: (1) identify release sources (vent stacks, pig traps, flanges, cut-outs, cold cuts, hot-tap machine, peat/organic soil methane, H2S in marsh); (2) classify zones (EN 60079-10-1 or operator zoning drawing); (3) avoid atmosphere (isolate, depressurise, purge with N2 to < 10 % LEL — operator's gas-free criterion governs, often 0 % LEL at hot work point); (4) avoid ignition sources (Ex-rated lamps/tools, earthing/bonding, no mobile phones, non-sparking tools, spark-free cold cutting); (5) continuous 4-gas monitoring (LEL, O2, CO, H2S; add H2 sensor or catalytic LEL calibrated for H2 on H2-ready/H2 lines); (6) Explosionsschutzdokument + hot-work permit + operator's Arbeitsverantwortlicher.
- Hot tap without gas escape (lock + tapping machine) = lower-risk procedure; controlled outflow = higher-risk, only in justified cases (DGUV I 203-090). Welding on live lines (sleeve/fitting) requires operator WPS for in-service welding (burn-through and cooling-rate limits) – pipeline discipline.
- N2 purge volume (screening): V_N2 ≈ k · V_geom with k = 1.5–2.0 for displacement purge [ANNAHME practice]; V_geom = π/4·ID²·L.

### Worked example 6 – N2 for gas-free tie-in of a DN 1000 section
- Inputs: ID = 1.016 − 2·0.0169 = 0.982 m; isolated length 2,000 m; k = 1.8.
- V_geom = 0.7574 × 2,000 = **1,515 m³**; V_N2 = 1.8 × 1,515 = **2,727 Nm³** → liquid N2 trailer + vaporiser on site; O2 check of pit (N2 asphyxiation risk) – pit gas monitor with O2 alarm 19 %.
- Decision: exclusion/Ex zone around vent stack (operator drawing, typically Zone 1 radius 3–5 m around outlet, Zone 2 beyond [verify per calc]); vent stack ≥ 3 m above ground [ANNAHME].

## M7 Confined spaces and work inside large pipes (DGUV R 113-004)
- Permit (Erlaubnisschein), Freimessung before and continuously, forced ventilation, attendant (Sicherungsposten) at entry, communication, rescue plan with time target (start of rescue ≤ 5 min, casualty out ≤ 15 min [ANNAHME company standard]).
- Ventilation: Q = max(n·V, v_min·A) ; V = A·L, n ≥ 4–10 air changes/h depending on contaminants; v_min ≈ 0.3 m/s along the pipe for welding fume removal [ANNAHME]; duct losses 20–30 %.

### Worked example 7 – entry into DN 2200 for internal joint repair
- Inputs: ID 2.126 m (with CML), work distance 150 m, v_min 0.3 m/s, duct loss 25 %.
- A = π/4·2.126² = **3.55 m²**; V = 533 m³; Q_v = 0.3 × 3.55 = 1.065 m³/s = **3,834 m³/h** (n = 7.2 /h ≥ 4 OK); fan ≥ 3,834/0.75 = **5,112 m³/h**.
- Rescue time: reach 150 m at 0.5 m/s stooped = 5 min + extraction on rescue sled 150 m at 0.25 m/s = 10 min → **15 min** = target, margin 0 → limit work distance to 120 m or add second access (cut-out/manhole). Decision: max 120 m from an open end.

## M8 Emergency and rescue concept – reporting points, response times
- Time to hand-over: T = t_alarm + t_ambulance(to reporting point) + t_escort(along ROW to casualty) + t_handover. Escort speed on haul road 15–20 km/h.
- Max ROW distance d = v·(T_target − t_alarm − t_amb − t_handover); spacing of reporting points s ≤ 2·d.
- Rescue from trench/pit: ladder access, spineboard, tripod/winch for pits > 3–5 m, rescue platform/mobile crane basket only if approved for personnel; Feuerwehr Höhenrettung lead time often > 20 min → own first response.

### Worked example 8 – reporting-point spacing on a 30 km route
- Inputs: target 15 min; t_alarm 1 min; t_amb 11 min [ANNAHME from Leitstelle]; t_handover 1 min; v = 20 km/h.
- d = 20 × (15 − 1 − 11 − 1)/60 = **0.667 km**; s ≤ **1.33 km** → points = ceil(30/1.33) + 1 = **24**.
- If tender lists 12 points: max T = 1 + 11 + (1.25 km/20 km/h·60 = 3.75) + 1 = **16.8 min** → miss → add 12 points (coordinates, signs, Leitstelle registration) as BGK/new item.

## M9 UXO (Kampfmittel) process
- Phases (AH/BFR KMR): A historical investigation (Luftbildauswertung by state KBD or licensed firm) → B technical survey (surface detection to ~2–3 m, borehole detection for deeper interventions) → C clearance/recovery of anomalies → written release (Freigabebescheinigung) per section.
- Triggers for borehole probing: sheet piles, piles, wells, wellpoints, horizontal drains in suspect areas, HDD/microtunnel pits, anchors; grid 1.0–1.5 m along sheet-pile axis, 1 hole per well, pits a grid of ~1.5 × 1.5 m [ANNAHME practice, confirm with KBD/expert].
- Hold point: no ground intervention in suspect area without release; stop-and-report on find; exclusion distances per DGUV I 201-027.

### Worked example 9 – borehole probing for a sheet-pile pit
- Inputs: pit 12 × 8 m sheet piles → perimeter 40 m; spacing 1.0 m; depth 8 m; rig output 30 holes/day [ANNAHME]; €100/hole + €2,500 mobilisation [ANNAHME market, verify RFQ].
- Holes = **40**; duration = 40/30 = 1.3 → **2 days**; cost = 40·100 + 2,500 = **€6,500**; per drive with launch + reception pits ≈ €13 k.

## M10 HSE organisation sizing and HSE cost (BGK)
- Field HSE officers per month: N_HSE = max(n_active_fronts, ceil(H/60)) (company/tender norm 1:50–1:75 for pipeline; client may prescribe) [ANNAHME]; HSE manager full-time from mobilisation to demobilisation (Sifa-qualified, German C1).
- First aiders: ≥ 10 % of persons present (> 20) per shift, ≥ 1 per crew/working front; Betriebssanitäter when > 100 present (DGUV V1 § 27).
- DGUV V2 Grundbetreuung (group I): 2.5 h × average employees per year, split Sifa/Betriebsarzt (≥ 20 % each).
- Headcount: calibrate from man-hours, not from crew sheets: H_avg = MH_total / (months × h/month); site evidence shows crew-sheet headcount understates real headcount by 20–30 % (indirects, subcontractors, visitors).

### Worked example 10 – 15-month spread, peak 300 persons
- Monthly headcount H: 60, 120, 180, 240, 300, 300, 280, 240, 200, 160, 120, 80, 60, 40, 20 (Σ 2,400 person-months, avg 160); active fronts 3 in months 2–11, else 1.
- N_HSE per month = 1, 3, 3, 4, 5, 5, 5, 4, 4, 3, 3, 2, 1, 1, 1 → **45 officer-months** + 15 manager-months.
- Cost: 45 × €10.5 k + 15 × €14.5 k = 472.5 + 217.5 = **€690 k** [ANNAHME loaded rates]. First aiders peak 30 (course fees borne by BG BAU; wage time 2 days × 30 = 60 person-days ≈ €24 k). DGUV V2: 160 × 2.5 × 15/12 = **500 h** Grundbetreuung (≥ 100 h Betriebsarzt).
- Check vs. benchmark: on a €80 M contract total HSE cost (staff + PPE-extra + training + equipment + welfare extras + traffic safety + UXO support) of 1.5–3 % = €1.2–2.4 M [ANNAHME benchmark] → staff ≈ 30–55 % of HSE total.

## M11 KPIs
- LTIF = LTI × 10⁶ / hours worked; TRIF = (LTI + RWC + MTC + fatalities) × 10⁶ / hours; severity = lost days × 10³ / hours; leading indicators: observations per 10³ h, inspections done/planned, permit audits, toolbox attendance.
- German statutory benchmark: reportable accidents (> 3 days off) per 1,000 FTE — all sectors 2023 ≈ 18.1 (DGUV); construction ≈ 45 (trade press 2023 [verify BG BAU]) ≈ 28 per 10⁶ h at 1,600 h/FTE.

### Worked example 11 – KPI check
- Inputs: 500,000 h, 2 LTI, 4 medical treatment cases, client target LTIF ≤ 1.0.
- LTIF = 2·10⁶/500,000 = **4.0** (target missed by 3.0); TRIF = 6·10⁶/5·10⁵ = **12.0**.
- Decision: LTIF > target → root-cause (Five Whys/ICAM), stand-down, targeted inspections; in tender, price realistic HSE staffing — LTIF targets ≤ 1.0 are achievable only with ≥ 1:60 HSE coverage and supervisor leadership programmes [ANNAHME experience].

## M12 Weather triggers (stop rules)
- Thunderstorm: stop lifting, work in open trench with metal, crane/boom work when lightning ≤ 10 km or thunder audible ("30/30": resume 30 min after last thunder) [company rule]; DWD warning level ≥ 2 thunderstorm → standby plan.
- Wind: lifting per chart; vacuum lifter typically ≤ 10 m/s; mobile crane per manual (often 9–14 m/s for the configuration); dust suppression > 8 m/s dry.
- Heat: from 26 °C measures (water, shade, breaks), 30 °C shift start earlier, 35 °C task-specific GBU (inside dark pipe surface temperature > 60 °C: gloves, cooling) [ANNAHME based on ASR A3.5 analogue]; UV-Index ≥ 3: cover, sunscreen, Angebotsvorsorge.
- Cold/frost: trench face checks after thaw; ice on mats; welding preheat (pipeline).
- Flood/heavy rain: trench flooding, buoyancy of empty pipe (GEO), escape from trench.
