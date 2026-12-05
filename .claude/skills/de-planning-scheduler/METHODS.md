# METHODS – Planning engineer (PLN)

Formulas, inputs, typical values and limits, followed by 10 worked examples. All typical values are planning values: mark them [ANNAHME] in project files and calibrate against company records and site evidence (`PRODUCTION_RATES.md §7`). Units: WD = working day, cd = calendar day, m/WD = metres of finished operation per working day per crew.

---

## 1 Overall planning sequence for a linear pipeline
1. Quantities per section (m, joints, welds, m³, crossings, tie-ins, test sections).
2. Windows and constraints → earliest/latest dates per section.
3. Spread concept (number, front end/tail end, special crews).
4. Rates per operation × section (crew-based derivation, §3).
5. Calendars (§5) → availability factor per month.
6. Durations = qty / (rate × availability) → logic and lags (§4) → CPM.
7. Resources (§6) → histogram, MH, MH/m → calibrate.
8. Risk (§9) → P50/P80. Options (§10). Time-related cost (§11).

## 2 Spread planning (Kolonnenplanung)
**Spread composition (Fließfertigung):** front end = ROW/UXO release, fencing, topsoil strip, haul road, (dewatering install), stringing, bending; middle = line-up/welding (root/hot pass, fill/cap), NDT, FJC/holiday test; tail end = trenching, (dewatering operate), lowering-in, ducts/cables, bedding/backfill, drains, tie-ins, haul-road removal, reinstatement. Special crews (own calendars): crossings (open bundle/watercourse), trenchless (HDD, MT, DP, auger, ram), tie-in/golden weld crew, stations/valve sites, test crew, CP crew.

**Pacing operation:** the slowest essential operation per spread sets the spread rate P_spread. Rule of thumb: DN ≤ 1200 in wet ground → trench + dewatering or soil stops pace; DN ≥ 1400 → welding, FJC (internal coating) and lifting pace.

**Number of spreads:**
`n_spreads = ceil( L_window / (P_spread × WD_available_in_window × a) )`
L_window = length that must be built inside a window; a = availability factor (§5). Check camp/peak labour, welders, sidebooms, and mobilisation cost (€0.4–1.5 m per extra spread for DN 1000, [ANNAHME]).

**Section length per spread:** 3–8 km between test-section limits, crossings, windows; a spread moves section to section with FS + 5–10 cd relocation.

**Front end vs. tail end:** front end must lead by ≥ (weld buffer) but not exceed the open-ROW/haul-road hire budget; tail end must close trench within the open-trench limit (§4) and before windows/winter. Tail end and reinstatement are the most underestimated parts (see PRODUCTION_RATES §6).

## 3 Productivity derivation (Leistungswert aus Kolonne)
**General:** `P [m/WD] = Q_h × H × η / q`
- Q_h = plant output per hour (m³/h, joints/h), H = productive hours/day (9.0–9.5 h shift → 7.5–8.5 h productive), η = job efficiency (0.65–0.85: moves, waits, small obstacles), q = quantity per metre (m³/m, joints/m).

**Welding (firing line):** `welds/WD = H × η × 60 / t_bottleneck` with t_bottleneck = cycle time of slowest station (min/joint).
- Weld metal per joint ≈ ρ × π × D × A_groove; A_groove (single-V 60°, gap 1.5 mm) ≈ 0.6 × t² (mm²). Scaling of weld time: `∝ D × t²`.
- Manual/semi-auto fill rate 1.5–2.5 kg/h arc-on, duty cycle 35–45 % → 0.6–1.0 kg/h per welder effective.
- m/WD = welds/WD × joint length (12, 16, 18 m) × (1 − share of in-trench welds).
- Repair rate r: extra time ≈ r × 1.5 × weld time; cut-outs ≈ r/5 (gas DN 1000 wet ground evidence r ≈ 7–8 %; water DN 2200 plan 3–5 %).

**Trench:** `q_trench = (b + B)/2 × h`, b = bottom width (D + 2 × 0.4–0.5 m working space for D > 0.7 m, [verify DIN 4124/DIN EN 1610 table]), B = b + 2h/tan β, h = cover + D + bedding. Excavator 30–36 t: 80–160 m³/h solid; with closed dewatering, peat or boulders 50–100 m³/h.

**Lowering-in:** joints/h from cycle 20–45 min/joint (side-booms/vacuum lifter) → normally paced by welding or trench.

**Backfill:** `P = Q_h × H × η / q_backfill`, q_backfill ≈ q_trench − pipe volume − bedding; compaction lifts 0.3 m slow it by 20–30 %.

**Linear plant on haul roads:** sand road 150–300 m/WD per crew, plates/mats 250–500 m/WD (plate availability is often the limit).

**Learning curve:** first 2–3 weeks of a new spread at 60–80 % of base; Wright curve with 85–90 % learning rate on cycle time per doubling of units is adequate for welding.

## 4 Linear scheduling, lags and buffers (Weg-Zeit-Diagramm / line of balance)
- Slope in a time-distance chart = rate (m/WD). Lines of the same section must not cross (crew conflict) and must keep a **minimum buffer** in space and time.
- **Start offset for a faster follower** (P_f > P_l) over section length L: `t0 = L/P_l − L/P_f + b_t` (b_t = time buffer 1–3 WD). For a slower follower: `t0 = b_d/P_l + b_t` (b_d = distance buffer).
- **Minimum lags (practice):** strip → weld ≥ 2–5 WD (stringing/bending between); weld → NDT ≤ 24–48 h; NDT → FJC 1–2 WD; FJC → lowering ≥ 1 WD (cure, holiday test); dewatering install → trench ≥ 5 WD pre-pumping; trench → lowering 0–3 cd; lowering → backfill 0–2 WD (survey before backfill!); backfill → reinstatement: next suitable season (BBB release).
- **Open-trench length:** `L_open(t) = x_trench(t) − x_backfill(t)`; limit from HSE/soil/permit/dewatering (typ. 500–2,000 m). If the formula for t0 above gives L_open > limit → pace followers (rate capped to leader) and accept idle cost (WE4).
- Use SS + FF lags (both) for overlapping linear activities in P6; FS only between sections.
- Time-distance construction in TILOS: one task per operation × section with start/end chainage; blocks for windows (bird, felling, road closure), crossings as vertical bars, soil type bands; productivity changes as slope breaks.

## 5 Calendars (Kalender)
**Working calendar:** Mo–Fr (or Mo–Sa), 9.0–10 h, public holidays of the Land (they differ!), winter break typically 20.12.–06.01. ArbZG: ≤ 10 h/day, average 8 h/WD over 6 months (48 h/week Mo–Sa), Sunday work prohibited (§9) except exemptions (§§10, 13).

**Availability factor per month:** `a_m = (WD_m − H_m − B_m − S_m − W_m) / (WD_m − H_m − B_m)` with H holidays, B break days, S soil-stop days, W weather days (welding). Duration in WD of the base calendar: `D = qty/(P × a_m)` – or, preferred in P6, a **soil calendar** with S_m non-work days spread through the month (e.g. every 3rd day in Nov) so dates come out right.

**Expected soil-stop days (DIN 19639 trafficability):** derive from DWD daily precipitation normals for the nearest station: stop day if P_day ≥ 5 mm (sand) / ≥ 3–4 mm (loess, clay) or 3-day sum ≥ 10 mm, plus 1 recovery day after events ≥ 15 mm [ANNAHME; agree with BBB]; calibrate against tensiometer/consistency records (ko1–ko3 workable, ko4+ stop, [verify thresholds in DIN 19639 Tab. 3]). Planning table for NW German lowland (sand/peat) in `PRODUCTION_RATES.md §5`.

**Welding weather:** habitats/shelters → 1–3 lost days/month Nov–Feb; preheat ≥ 50–100 °C in cold; FJC (shrink sleeves/tape) needs surface ≥ +5 °C and ≥ 3 K above dew point [verify product data sheet].

**Frost/winter:** no earthworks with frozen soil handling (topsoil/subsoil, DIN 19731/18915); backfill not with frozen material; plan closures (end caps, trench closed) before the break.

**Window calendars:** felling 01.10.–28./29.02. (§39 (5) BNatSchG), ground-breeding birds ≈ 01.03. (often 01.02.) – 31.07. (10.07. lapwing typical), amphibian migration Feb–Apr, fish spawning windows in watercourses, bats (lighting), harvest/farm access, school holidays (road closures), test-water abstraction low-flow (Jun–Sep), shutdowns of existing lines for tie-ins. Each window = a bar with "no work" for the affected chainage, linked to activities by FS/SF or FNLT.

## 6 Resources, histogram, man-hours (Ressourcen / Personalganglinie)
- Load each activity with crews (persons by trade, plant) per WD; MH = Σ persons × h/WD × WD.
- **MH/m** = total MH / route length – report by category: own direct, own indirect (site management, QA, HSE, survey, supervision), subcontract; and machine hours/m.
- **Cross-check:** Σ monthly average headcount × productive hours of that month (real WD, not 200 h flat; winter break!) must equal the activity-based MH within ± 5 %.
- **Levelling:** cap peak to camp/welders/plant; shift non-critical activities within float first; then stretch durations (resource-dependent duration); finally add crews. Peak/average headcount ratio 1.4–1.8 is normal for a single-season line job; > 2.2 indicates an unrealistic peak.
- **Indirect staff** (site team) ≈ 15–25 % of on-site persons at peak; constant across the job → dominant in tails.

## 7 Critical path and float (Kritischer Weg / Puffer)
- TF = LS − ES; FF = ES(succ) − EF. Critical = TF ≤ threshold (0–5 WD); near-critical ≤ 15–20 WD.
- Longest-path test in P6 (not only TF ≤ 0) when calendars differ; multi-calendar float is in the activity's own calendar.
- Constraints: only contract milestones (start, Vertragsfristen) and window limits (FNLT) – each documented; no "Mandatory" constraints (they break logic).
- Float ownership: state in the basis memo that float belongs to the project (common in German practice unless contract says otherwise); weather and soil allowance are shown explicitly, not as float.
- Hidden critical paths: shared crews (station mechanical, tie-in crew, HDD rig) – model them as resources and level, or as sequential logic.

## 8 Data structures – P6 XER, MSPDI XML, WBS, codes
**XER (text, tab-separated):** `ERMHDR` header line, then per table `%T <table>`, `%F <fields>`, `%R <row>` …, end `%E`. Core tables: `PROJECT`, `CALENDAR` (clndr_data holds workweek + exceptions), `PROJWBS` (wbs_id, parent_wbs_id, wbs_short_name, wbs_name), `TASK` (task_id, wbs_id, clndr_id, task_code, task_name, task_type TT_Task/TT_Mile/TT_FinMile/TT_LOE/TT_WBS, duration_type, target_drtn_hr_cnt, early/late dates, cstr_type, cstr_date), `TASKPRED` (task_id, pred_task_id, pred_type PR_FS/PR_SS/PR_FF/PR_SF, lag_hr_cnt), `ACTVTYPE`/`ACTVCODE`/`TASKACTV` (activity codes), `RSRC`/`TASKRSRC` (resources, target_qty), `UDFTYPE`/`UDFVALUE` (e.g. start/end chainage). Durations in hours → set hours/day consistently (e.g. 9 or 10) in calendar and export. [verify against Oracle XER Import/Export Data Map for the P6 version]
**MSPDI XML (MS Project, also TILOS import):** `<Project>` → `<Calendars>`, `<Tasks><Task>` (UID, ID, Name, WBS, OutlineLevel, Start, Finish, Duration `PT72H0M0S`, ConstraintType/Date, `<PredecessorLink>` PredecessorUID, Type 0=FF 1=FS 2=SF 3=SS, LinkLag in tenths of minutes, LagFormat), `<Resources>`, `<Assignments>`, `<ExtendedAttributes>` (chainage fields).
**WBS (example):** Project › Phase (00 Pre-construction, 10 Engineering/Permits, 20 Procurement, 30 Mainline by section S1…Sn, 40 Crossings/trenchless, 50 Stations, 60 Test & commissioning, 70 Reinstatement, 80 Close-out) › Section › Operation.
**Activity ID:** `<section>-<op>` (S3-TR, S3-BF1), crossings `X<nnn>`, HDD `H<nnn>`, stations `K<nnn>`, tests `T<nnn>`, windows `E<nnn>`, milestones `M<nnn>`. Keep IDs stable across revisions.
**Activity codes:** SPRD (spread), SECT, OPS (CL TS RD DW ST BE WL NDT FJ TR LW DU BF DN TI RE), DISC (PIP GEO XNG …), RESP (own / NU-xx), OZ (LV item), CAL (std/soil/weld/24h), WIN (window id), PHASE; UDF KM_FROM/KM_TO (numeric) for TILOS.

## 9 Schedule risk analysis (Monte Carlo, P50/P80)
- Inputs: 3-point durations per activity family (triangular or PERT), risk events (probability, impact, affected activities), correlation between activities of the same crew/ground (ρ 0.5–0.8), calendar risk (extra stop days).
- Typical ranges (−/+ of base): welding −10/+25 %; earthworks wet season −10/+40 %; dewatering −10/+50 %; trenchless −15/+60 %; approvals/permits 0/+100 %; station mechanical −5/+30 %; tests −10/+40 %.
- Triangular: mean = (a+m+b)/3; for x > m: `F(x) = 1 − (b−x)²/((b−a)(b−m))` → `P80 = b − √(0.2 (b−a)(b−m))`.
- **Merge bias:** P(milestone on time) = Π P(path_i on time) for independent near-critical paths.
- Run ≥ 1,000 iterations (tools: Primavera Risk Analysis legacy, Safran Risk, Deltek Acumen Risk, @RISK, Python). Report: deterministic date, P50, P80, criticality index, sensitivity (tornado), drivers.
- Tender rule: contract date should be ≥ P80 of the bid programme; otherwise price acceleration option/tail allowance and show it to LAW/EST.

## 10 Acceleration (Beschleunigung) – options and cost
Cost slope `k = ΔC / ΔT` (€/WD gained). Compare with: BGK per WD saved, penalty exposure (rate × days × probability), and opportunity.
| Option | Typical gain | Cost drivers / limits |
|---|---|---|
| Saturday work (Mo–Sa) | +15–18 % capacity | wage surcharges (tariff), BBB/neighbour/noise acceptance, ArbZG 48 h/week |
| Extended shift 10 h | +5–10 % | productivity loss with sustained overtime (≈ −10 % at 50 h/week, −15–20 % at 60 h/week over > 4 weeks [verify]), ArbZG |
| Night shift | only trenchless/HDD/road crossings | AVV Baulärm (20–07 h), lighting vs bats, −20 % productivity |
| Extra crew in pacing operation | 1:1 on that operation | mob/demob, plant, supervision; double crews in one section need ≥ 1 km separation |
| Extra spread | 30–50 % on mainline | €0.4–1.5 m mobilisation + full plant set + indirects |
| Mechanised welding / internal clamp + AUT | +30–60 % weld rate | WPQR, AUT qualification, lead time 3–6 months |
| Second station/tie-in crew | removes shared-crew critical path | 12–16 persons, early isometrics/material |
| Extra haul road / mats | fewer soil-stop days (−30–60 %) | €/m hire per week; BBB approval |
| Pre-tested strings / gaps | decouples windows | golden welds 100 % NDT, extra tie-ins |
| Splitting test sections | earlier tests | more fill/dewater cycles, water permits |

## 11 Time-related cost (zeitabhängige Kosten)
BGK per week = site team + site establishment hire + vehicles + haul-road/plate/mat hire + dewatering operation + security + insurance/guarantees share. Typical ranges in `PRODUCTION_RATES.md §8`. Tail phases (tests, drying, reinstatement) carry a reduced team; price them separately.

## 12 Delay and disruption (VOB/B §6, §642 BGB)
- **Notice:** §6 Abs.1 VOB/B – written, without delay (unverzüglich), cause + hindering effect; if missing, entitlement only if facts and effect were obvious to the client.
- **Entitlement to time:** §6 Abs.2 Nr.1 – client risk sphere, strike/lockout, force majeure/unavoidable; Nr.2 – weather normal at bid time is **not** a hindrance → your calendar defines "normal".
- **Extension:** §6 Abs.4 – `EOT = duration of hindrance + restart allowance + shift into less favourable season`.
- **Duty to mitigate:** §6 Abs.3 – continue work as far as reasonable, resume immediately.
- **Money:** §6 Abs.6 – damages for proven loss if client at fault (lost profit only for intent/gross negligence); §642 BGB – compensation for client default in cooperation (Annahmeverzug), during the default only, based on the contract price shares of idle resources (BGH VII ZR 33/19); weather is not a client cooperation duty (BGH VII ZR 194/13); §2 Abs.5/6 VOB/B and §650b/c BGB for ordered changes/acceleration.
- **Proof (German courts):** konkrete, bauablaufbezogene Darstellung (BGH VII ZR 224/00, VII ZR 141/03): planned sequence (consistent with calculation), actual sequence, each disruption with cause → affected activities → time effect → cost, float consumption, own causes separated.
- **Analysis methods** (AACE 29R-03 MIPs / SCL Protocol 2017): as-planned vs as-built (observational, MIP 3.1/3.2) – simple, good for summaries; windows/contemporaneous period analysis (MIP 3.3–3.5) – best with monthly updates; time impact analysis (modelled additive, MIP 3.6/3.7) – insert fragnet into the last update before the event, re-run CPM, difference = impact – preferred for prospective EOT; collapsed as-built (subtractive, MIP 3.8/3.9) – when no reliable baseline. In Germany: present a "störungsmodifizierter Soll-Ablauf" per event, chained.
- **TIA steps:** (1) last accepted update before event; (2) fragnet (new/changed activities, links, durations from contract rates); (3) insert, re-schedule with data date = event date; (4) compare milestone dates; (5) subtract own concurrent delay; (6) apply §6 Abs.4 season/restart additions; (7) document with daily reports, BBB stop logs, DWD data, photos, letters.

---

## Worked examples

### WE1 – DN 1000 mainline welding rate and duration (gas, 18 m joints)
Inputs: 30.0 km, joints 18 m → 1,667 mainline joints; shift 9.5 h, η = 0.75; bottleneck station (root+hot pass, 2 welders each side) cycle 25 min; weather loss 10 % (Oct–Mar).
welds/WD = 9.5 × 0.75 × 60 / 25 = **17.1**; effective = 17.1 × 0.90 = **15.4 welds/WD = 275 m/WD**.
Duration one spread: 1,667 / 15.4 = **108 WD** (+ ~10 WD learning curve). With 2 spreads ≈ 60 WD each.
Check vs evidence: wet-ground DN 1000 lot calibrated at 230 m/WD per spread (incl. repairs 7.7 %, ground/soil waits) → plan base 230–275 m/WD; margin of the computed rate over evidence +20 % → use 230 m/WD as tender base, 275 as high case.

### WE2 – DN 2200 water main: weld deposition check of a "5 welds/day" plan
Inputs: 2,235 × 22.5 mm, 12 m joints, ≈ 20 kg weld metal per joint (single-V); fill/cap 2.0 kg/h arc-on, duty 40 % → 0.8 kg/h per welder; 12 welders × 9.5 h = 114 welder-h/WD.
Weld time per joint = 20/0.8 = 25 welder-h → capacity = 114/25 = **4.6 welds/WD = 55 m/WD**.
Plan 5.0 welds/WD → margin **−8 %** (plan optimistic). To reach 5.0: 13 welders or 2.2 kg/h (mechanised fill). With 10 welders: 95/25 = 3.8 welds/WD (−24 %).
Scaling lesson: weld time per metre DN 2200/22.5 vs DN 1000/16.9 = (2235×22.5²)/(1016×16.9²) × (18/12) = 3.9 × 1.5 = **5.8×**.

### WE3 – Soil-moisture calendar: backfill of a 4.8 km section Nov–Jan
Inputs: backfill 210 m/WD → 22.9 productive WD; start 03.11.; stop days Nov 7 of 20 WD (a = 0.65), Dec 7 of 22 pro rata on 14 WD before break (4.5 → 9.5 productive), break 20.12.–06.01., Jan 8 of 21 (a = 0.62).
Nov 13.0 + Dec 9.5 = 22.5 productive by 19.12.; remaining 0.4 / 0.62 = 0.65 WD → finish **≈ 08.01.** Naive calendar (no stops): 22.9 WD from 03.11. → **≈ 03.12.** Difference **≈ 5 weeks** (incl. break). If a bird window starts 01.02., remaining float = 16 WD in January terms; one wet month (+4 stop days) uses 25 %.

### WE4 – Line of balance with open-trench limit
Inputs: section 5,000 m; trench 180 m/WD (leader), lowering 300 m/WD, backfill 210 m/WD; buffer 2 WD; open-trench limit 1,500 m.
Unpaced: lowering offset t0 = 5000/180 − 5000/300 + 2 = 27.8 − 16.7 + 2 = **13.1 WD**; backfill starts 16 WD → at t = 16 trench is at 2,880 m, backfill at 0 → **L_open = 2,880 m > 1,500 m** ✗.
Paced: lowering and backfill capped at 180 m/WD, lowering starts at 2 WD, backfill at 5 WD → L_open = 180 × 5 = **900 m** ✓ (margin 600 m). Cost: lowering crew idle 40 % (300→180) and backfill idle 14 % → price as standby or share crews between two sections.

### WE5 – Man-hour calibration (MH/m) on a DN 1000 gas lot
Evidence (anonymised): 29.4 km DN 1000, ≈ 54 % closed dewatering, 2 valve stations, ≈ 10 trenchless drives, 527k MH at ready-for-test → **17.9 MH/m all-in**: own direct 6.2, own indirect 3.3, subcontract 8.4 MH/m; machine hours 10.3 h/m.
An earlier internal estimate had 154k own MH = **5.2 MH/m** vs evidence own 9.5 MH/m → factor **1.8 too low**. The rebuilt activity-based model gave 528.6k (+0.25 %), own direct +3.6 %, sub −1.3 % → accepted. Lesson: always compute MH/m by category and compare before EST freezes.

### WE6 – Monte Carlo short-cut: P80 and merge bias
Station path triangular (a, m, b) = (280, 300, 345) WD; contract = 312 WD (deterministic float 12 WD).
Mean = 308.3 WD; P80 = 345 − √(0.2 × 65 × 45) = **320.8 WD** (8.8 WD late); P(≤ 312) = 1 − 33²/(65 × 45) = **0.63**.
Second near-critical path (line → test → drying) with P(on time) = 0.70 → P(milestone on time) = 0.63 × 0.70 = **0.44**. Conclusion: 12 WD float is ≈ P45 – price a tail allowance or an acceleration option (the real comparable job used the entire buffer).

### WE7 – Acceleration cost slope: second station crew
Option: second station mechanical crew (14 persons × 4 months) ≈ €380k [ANNAHME]; gain on deterministic path 3 WD, but it removes one of two merging paths → P(on time) rises from 0.44 to 0.70 (WE6).
k = 380k/3 = €127k per WD (deterministic) → not economic on BGK alone (BGK ≈ €25–35k/WD full team [ANNAHME]). Risk view: penalty 0.2 %/WD on €100 m capped 5 % [ANNAHME, check contract] → expected late days fall from ≈ 6 to ≈ 2 → saving ≈ 4 × (200k + 30k) = €920k > €380k → **offer as priced option/recovery measure**, not in base.

### WE8 – VOB/B §6 Abs.4 extension of time
Event: archaeology release late, earthworks of a section blocked 15 WD in September; 20 productive WD of earthworks now fall into November.
Availability Sep a = (22 − 3)/22 = 0.86; Nov a = 13/20 = 0.65. Needed WD Sep 20/0.86 = 23.3; Nov 20/0.65 = 30.8 → season shift **+7.5 WD**. Restart (remobilise, re-establish dewatering) **+2 WD**.
EOT = 15 + 2 + 7.5 = **24.5 → 25 WD**. If the shift pushes the section into a breeding window (01.02.), add the window: knock-on up to 5 months – show it with TIA on the last update.

### WE9 – Pipe delivery curve vs. consumption (free-issue pipe)
DN 1000 × 16.9 mm: m = π × (1.016 − 0.0169) × 0.0169 × 7,850 = **416 kg/m** → 18 m joint ≈ 7.5 t (+ coating ≈ 7.7 t). Two spreads at 230 m/WD = 460 m/WD = 26 joints/WD ≈ 200 t/WD → 9–13 truckloads/WD (2–3 joints per extendable trailer).
Yard buffer 10 WD consumption = 4.6 km (≈ 256 joints); call-off lead time from client mill/stock typically 2–4 weeks → call-off plan weekly. DN 2200 × 22.5 mm: 1,228 kg/m → 12 m joint 14.7 t, 1 joint per truck.

### WE10 – Pressure-test section durations (gas, water)
Section 12.7 km DN 1000: water volume = π/4 × 0.982² × 12,700 ≈ **9,620 m³**. Fill at 150 m³/h (pump + permit limit) = 64 h ≈ 7 WD (24 h operation 2.7 d); temperature stabilisation 1–2 d; strength + tightness test per DVGW G 469 / client spec (e.g. ≥ 24 h hold [verify procedure]) 2 d; dewatering + pigging 2–3 d; documentation 1 d → **≈ 12–15 WD** incl. set-up (calendar 24 h for fill/hold). Three sections in series with water re-use need ≥ 3–4 weeks between tests; drying to −20 °C dew point for 30 km ≈ 10–20 d [ANNAHME].
