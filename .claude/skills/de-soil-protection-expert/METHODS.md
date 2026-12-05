# METHODS – Soil protection engineering for large-diameter pipelines (DN 600–2400)

Units: 1 N/cm² = 10 kPa; 1 kg/cm² = 98.1 kPa = 9.81 N/cm²; 1 cbar = 1 kPa = 10 hPa (suction). 1 bar ≈ 100 kPa.
All numbers marked [ANNAHME] are planning values – replace with project data and state the source.

---
## 1 Consistency, moisture and trafficability (DIN 19639 / DIN 19682-5 / KA5)
| ko (cohesive) | feu (all soils) | Field test (Fingerprobe at working depth) | Current compaction sensitivity | Trafficability / workability (DIN 19639 principle) | Suction orientation [verify] |
|---|---|---|---|---|---|
| ko1 hart/fest | feu1 trocken | hard, does not knead, crumbles/powders | very low | trafficable, workable | > ~ 300 hPa (> 30 cbar) |
| ko2 halbfest | feu2 schwach feucht | crumbles when rolled to 3 mm, breaks | low | trafficable, workable | ~ 100–300 hPa |
| ko3 steif | feu3 feucht | rollable to 3 mm, then breaks; finger mark visible | medium | trafficable with adapted plant (nomogram); workability restricted | ~ 60–100 hPa |
| ko4 weich | feu4 sehr feucht | easily kneadable, rolls < 3 mm without breaking | high | only on haul road / load distribution; no soil works | ~ 30–60 hPa |
| ko5 breiig | feu5 nass | squeezes through fingers when pressed | very high | no traffic, no soil works | < 30 hPa |
| ko6 zähflüssig/flüssig | feu6 sehr nass | flows; free water | extreme | no traffic | ~ 0 |
- Assess at the depth of the working horizon; if consistency varies with depth form a representative mean (BSK practice). Sand (non-cohesive) is rated by feu only.
- Measurement set: tensiometers at 20 and 40 cm (on stripped planum 40/60 cm), 1 station per soil unit and active front, ≥ 1 per 500–1,000 m of active front; rain gauge on site; DWD forecast; Fingerprobe at 3 points per front; ponding and rut check (rut > 10 cm on unprotected soil = stop and reassess).
- Swiss practice (BAFU/cantonal, widely used as method): < 6 cbar no traffic, no soil works; 6–10 cbar only from mats/gravel road, soil must be "schüttfähig"; > 10 cbar per nomogram. Autumn to spring suction rarely exceeds ~12 cbar.

## 2 Machine contact pressure and suction limit (machine register)
**Crawler average ground contact pressure** (ISO 16754 principle):
`p = m · g / (2 · b · L)`  m operating mass [kg], b shoe width [m], L track contact length (idler–sprocket centres) [m].
Tag: GREEN p ≤ 41 kPa (4.1 N/cm²) · YELLOW ≤ 80 kPa (8.0 N/cm²) · RED > 80 kPa or any wheeled/lifting machine with concentrated loads [take project limits].
**Lifting machines:** the static average under-states the load. Sideboom/excavator lifting a joint transfers 70–90 % of mass + load to the lift-side track and shifts it to the front: use `p_lift ≈ (m + Q) · g · k / (b · L)` with k ≈ 0.75 [ANNAHME]; typical 110–150 kPa for 50–70 t sidebooms with 7–10 t joints.
**Wheeled:** `p ≈ tyre inflation pressure + 10–20 %` (rigid carcass); trucks 5–9 bar → RED on unprotected soil; agricultural tyres with tyre-pressure control 0.8–1.5 bar → allowed for seeding/loosening.
**Suction limit (Swiss nomogram formula, method source):**
`ψ_min [cbar] = m [t] × p [kg/cm²] × 1.25`  – the machine may drive on unprotected soil only if measured suction ≥ ψ_min.

### Worked example 1 – excavator register entries
| Machine | m [t] | b [m] | L [m] | p [kPa] | Tag | ψ_min [cbar] |
|---|---|---|---|---|---|---|
| 22 t excavator, 800 mm shoes | 22 | 0.80 | 3.30 | 22,000×9.81/(2×0.8×3.3) = **40.9** | GREEN (margin 0.1 kPa → treat as YELLOW unless data sheet confirms) | 22 × 0.417 × 1.25 = **11.5** |
| 36 t excavator, 800 mm | 36 | 0.80 | 3.85 | 353,160/6.16 = **57.3** | YELLOW (margin 22.7 kPa) | 36 × 0.584 × 1.25 = **26.3** |
| 36 t excavator, 900 mm | 36 | 0.90 | 3.85 | 353,160/6.93 = **51.0** | YELLOW | 36 × 0.520 × 1.25 = **23.4** |
| 60 t sideboom static | 60 | 0.90 | 4.00 | 588,600/7.2 = **81.8** | RED | 60 × 0.834 × 1.25 = **62.5** |
Result: in autumn (ψ ≈ 6–12 cbar) only the 22 t class can work off-road; 36 t needs mats/road; sidebooms always on road. Cross-check: canton example 24 t, 0.39 kg/cm² → 11.7 ≈ 12 cbar; 0.52 → 15.6 ≈ 16 cbar (matches source).

## 3 Haul road (Baustraße) bearing – 2:1 load spread
`σ_z = p0 · B · L / ((B + z)(L + z))`  B, L footprint [m], z layer thickness [m]. Requirement σ_z ≤ admissible on the soil below (project limit, e.g. 80 kPa or 41 kPa); for plates add the plate size as new footprint.
Layer types: sand 0/2–0/4 on geotextile GRK ≥ 3 (≥ 100 kN/m recommended); crushed 0/45 for pads and slopes; steel plates (overlap ≥ 0.20 m); timber/HDPE mats; double mats on peat; "Dutch" road = sand wrapped in geotextile + chips/plates. Odemark check for Ev2 if trucks: E_eq ≈ E_layer · (h/a)·… use GEO.

### Worked example 2 – sideboom lane
Lift-side track p0 = 125 kPa [ANNAHME] on 0.9 × 5.5 m → P = 618.8 kN.
- z = 0.30 m sand: 618.8 / (1.20 × 5.80) = **88.9 kPa > 80 → NOT OK** (−11 %).
- z = 0.55 m: 618.8 / (1.45 × 6.05) = **70.5 kPa ≤ 80 → OK**, margin 9.5 kPa (12 %).
- For a GREEN soil (41 kPa): (0.9+z)(5.5+z) = 15.09 → z² + 6.4 z − 10.14 = 0 → **z = 1.31 m** – not economic → plates on 0.30 m sand or mats.
Decision: sideboom lanes 0.55 m or plates over 0.30 m; general traffic lane 0.30 m.

## 4 Topsoil and subsoil – volumes and windrow geometry
`V_loose per m = w_strip · t · LF`  (LF topsoil 1.10–1.25, subsoil 1.15–1.30) [ANNAHME].
Trapezoid windrow: `A = c·H + m·H²`, base `B = c + 2·m·H` (c crest ≥ 0.5–1.0 m, m = cot(slope), 1:1 to 1:1.5). Required base for given H: `B = (V/H) + m·H`. Utilisation = V / A_max(B_available).
Number of windrows: topsoil (1), each subsoil layer ≥ 20 cm thick (T1/T2/T3), peat separately. Set-back from trench edge per geotech (≥ 0.6 m DIN 4124; commonly 2 m+).

### Worked example 3 – topsoil windrow fit
Full strip 30 m, t = 0.35 m, LF 1.15 → V = 12.08 m³/m. H = 2.0 m, 1:1: c = (12.08 − 4.0)/2 = 4.04 m, **B = 8.04 m**. Strip cross-section reserves 7.5 m: A_max = 2×3.5 + 4 = 11.0 m² → **utilisation 110 % → NOT OK**. With 1:1.5 slopes: A_max = 2×1.5 + 1.5×4 = 9.0 → 134 %.
Options: (a) trench-only strip 7.5 m: V = 3.02 m³/m → H ≈ 1.1 m on 4 m base, OK; (b) widen the windrow zone to 8.5 m (land!); (c) off-site store (haul + concept). Evidence: on a water main the 7.5 m windrow zone was 114–176 % used in wide special sections.

### Worked example 4 – soil balance and peat surplus
DN 1000 (OD with coating 1.022 m): pipe displacement π/4 × 1.022² = **0.82 m³/m**. In peat (no reuse in pipe zone) bedding sand ~3.0 m³/m replaces peat → surplus peat ≈ 0.82 + 3.0 = 3.8 m³/m bank. 700 m of peat → **2,670 m³** to high-value reuse (renaturation, compost works) – not landfill. In mineral soils pipe displacement alone: 25 km × 0.82 = 20,500 m³ plus bedding displacement → GEO soil balance.

## 5 Weather / soil-moisture downtime model (stop days)
**Rain-event model (planning):**
`Lost_CD(month) = N≥10 · (1 + r) + N5–10 · f` (cap at 0.8 × days in month)
`Lost_WD = Lost_CD × 5/7` (or × working days/calendar days of the shift pattern)
N≥10, N5–10 = mean days with ≥ 10 mm and 5–10 mm (DWD CDC, nearest station, 1991–2020). r = recovery days after a ≥ 10 mm event, f = fraction of a day lost after 5–10 mm.
| Soil class | r summer (May–Aug) | r transition (Mar–Apr, Sep–Oct) | r winter (Nov–Feb) | f |
|---|---|---|---|---|
| Sand, low sensitivity | 0.3 | 0.6 | 1.0 | 0.1 |
| Loam/silt (loess), medium–high | 1.0 | 2.0 | 4.0 | 0.4 |
| Clay, Pseudogley | 2.0 | 3.0 | 6.0 | 0.6 |
| Gley/groundwater soils, organic | 1.5 | 3.0 | 6.0 | 0.6 |
[ANNAHME – calibrate in the first 4 weeks with the BBB log]
**Evapotranspiration check (why winter is a closure, not a stop count):** water to remove from ko4 → ko3 in the top 0.3 m ≈ 3–5 vol % = 9–15 mm. Drying rate of bare/stripped soil ≈ 0.5–0.7 × ET0. ET0 northern Germany ≈ Jan 0.3, Feb 0.6, Mar 1.2, Apr 2.2, May 3.2, Jun 3.6, Jul 3.6, Aug 3.0, Sep 1.9, Oct 1.0, Nov 0.4, Dec 0.2 mm/d [verify DWD]. Recovery days ≈ 12 mm / (0.6 × ET0): Jul ≈ 5.6 d (gravity drainage shortens it to 1–2 d on loam), Nov ≈ 50 d → cohesive soils that get wet in Nov–Feb stay wet: plan **season closure** for topsoil strip/return on cohesive soils, keep only works on haul roads.
Apply the lost WD only to soil-limited activities (ROW prep, topsoil strip, haul-road build on unprotected soil, trench/backfill off-road, drains, topsoil return, deep loosening, archaeology strip). Welding, NDT, FJC, stringing and lowering from a finished haul road are not soil-limited. Weight by the share of the active front in each soil class.

### Worked example 5 – monthly lost WD (northern lowland, inputs [ANNAHME])
N≥10 = 1.8/1.4/1.5/1.2/1.7/2.2/2.4/2.4/1.8/1.9/1.9/2.0; N5–10 = 3.2/2.8/3.0/2.6/2.8/3.0/3.0/2.8/2.8/3.0/3.3/3.3 (Jan–Dec).
| Soil | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec | Year |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sand | 2.8 | 2.2 | 1.9 | 1.6 | 1.8 | 2.3 | 2.4 | 2.4 | 2.3 | 2.4 | 2.9 | 3.1 | 28.1 |
| Loam | 7.3 | 5.8 | 4.1 | 3.3 | 3.2 | 4.0 | 4.3 | 4.2 | 4.7 | 4.9 | 7.7 | 8.1 | 61.6 |
| Clay | 10.4 | 8.2 | 5.6 | 4.5 | 4.8 | 6.0 | 6.4 | 6.3 | 6.3 | 6.7 | 10.9 | 11.4 | 87.5 |
| Gley/organic | 10.4 | 8.2 | 5.6 | 4.5 | 4.2 | 5.2 | 5.6 | 5.5 | 6.3 | 6.7 | 10.9 | 11.4 | 84.5 |
Example check October loam: 1.9 × (1 + 2.0) + 3.0 × 0.4 = 6.9 CD × 5/7 = **4.9 WD**. A route with 60 % sand / 30 % loam / 10 % gley in October: 0.6×2.4 + 0.3×4.9 + 0.1×6.7 = **3.6 WD** per soil-limited crew.
Split: events ≥ 20 mm and ponding = contractor weather risk (unless contract says otherwise); stops ordered by the client's BBB on sensitive soils above the priced allowance = client risk if LV has a standby item → record `instructed_by`, VOB/B §6(1) notice.
Evidence (anonymised): DN 1000 gas line in wet lowland, 15 months: model 51.7 WD vs 12 WD priced; DN 2200 water main: 29–32 WD per season vs 10 d in LV. **Default: LV allowances are 3–4× too low.**

### Worked example 6 – cost of stop days
Idle spread-day (soil-limited crews only): 22 workers × 10 h × 55 €/h = 12.1 k€ + standby plant 12 units × 450 €/d = 5.4 k€ + supervision/site share 2.5 k€ = **20.0 k€/WD** [ANNAHME]. Gap 51.7 − 12 = 39.7 WD × 18–20 k€ = **0.71–0.79 m€**. Mitigation value: haul road first + welding decoupled cuts the idle share to ~40 % → 0.3 m€.

## 6 Plates and mats – quantity and dwell-time rental
`n_plates = L_road / l_eff` (l_eff = plate length − overlap, e.g. 2.0 m wide plates laid across: 1.8 m/plate); `Cost = n × rate_day × dwell_days + 2 × handling`. Dwell = from build to removal of that section in the schedule (not the crew duration!).
### Worked example 7 – plate dwell
12,000 m plates / 1.8 m = 6,667 plates. Priced dwell 5 months (152 cd); schedule shows mean 8.9 months (270 cd) because removal waits for backfill, drains, bird windows. Extra 118 cd × 6,667 × 1.0 €/plate/cd [ANNAHME] = **0.79 m€** (evidence-based estimate 0.77 m€). Mitigation: move plates forward in a rolling pool (pool = dwell-days needed ÷ project days) – only possible if removal is not blocked by ecology windows.

## 7 Sand/mineral haul road quantities
`A = h · (c + m·h)`, `t/m = A × compaction factor × ρ`; geotextile `w = c + 2·m·h + 2 × 0.5 edge + overlap share`.
### Worked example 8 – 1 km sand road 0.30 m, crown 6.0 m, slopes 1:1.5
A = 0.30 × (6.0 + 0.45) = 1.94 m³/m; × 1.15 × 1.9 t/m³ = **4.2 t/m** → 4,230 t/km = 163 truck loads in (26 t) and the same out. Geotextile (6.0 + 0.9 + 1.0) × 1.1 = **8.7 m²/m**. Cost [ANNAHME 2026]: sand 14 €/t × 4.2 = 59 €/m; geotextile 8.7 × 2.0 = 17 €/m; place/compact 12 €/m; remove/load 15 €/m; reuse/disposal 4.2 × 6 = 25 €/m → **≈ 128 €/m** + passing bays (40 × 3 m every 300 m ≈ +7 %) → **≈ 137 €/m**; 0.55 m layer ≈ 210–230 €/m. Evidence: wet-lowland gas line – haul road 26 km on a 29 km lot (≈ 89 % of length), 147,800 t imported.

## 8 Recultivation quantities
Areas: strip (ha) = Σ length × strip width; trafficked footprint (haul roads, pads, accesses) for deep loosening; topsoil return volume = stripped volume; seeding area = strip; liming per BBB analysis (pH, CaO 1–2 t/ha); follow-up management years × area (if contractor scope).
### Worked example 9 – 25 km route, strip 32 m
Strip 80 ha. Deep loosening on haul-road and pad footprint 25 km × 10.6 m = 26.5 ha + special areas 6 ha = 32.5 ha: 40 % dynamic (cohesive/wet) 13 ha × 1,800 €/ha = 23.4 k€; 60 % rigid 19.5 ha × 700 €/ha = 13.7 k€. Topsoil return 25 km at 500 m/d = 50 WD + 25 % stop allowance (autumn) = 63 WD. Seeding legumes 80 ha × 250 €/ha = 20 k€; follow-up management 2 years × 80 ha × 400 €/ha = 64 k€ (only if contractor scope – often client/farmer under framework agreement). Liming 30 ha × 150 €/ha = 4.5 k€. Organic soils: no deep loosening (mineralisation).

## 9 BBB staffing and monitoring
Rule: 1 BBB per 1–2 active soil fronts within ~10–15 km of route; ≥ 2 BBB on routes > ~50 km or with 2 spreads; soil technician for tensiometer reading/logs (can serve 2 fronts); presence daily at 06:30–07:00 decision in wet season, 2–3 days/week in dry season.
### Worked example 10 – BBB cost (contractor side)
29 km, 2 spreads, 15 months active + 4 months recultivation. BBB (contractor's soil supervisor, even if client has a BBB): 2 × 15 × 21 × 0.8 = 504 d + 1 × 4 × 21 × 0.6 = 50 d → 554 d × 950 €/d = **526 k€**; technician 315 d × 450 €/d = 142 k€; tensiometers 30 stations × 450 € = 13.5 k€; reporting/GIS 20 k€ → **≈ 0.70 m€** [ANNAHME day rates].

## 10 Peat and organic soils – method
- Green road (no strip) with double mats or Dutch road; GREEN plant or moor tracks (≥ 700 mm, often 900–1,100 mm), 20–30 kPa.
- Dewatering: start as late, stop as early as possible; GW monitoring; settlement risk to neighbours.
- Separate dry fibrous upper peat and wet deep peat; heaps covered/kept moist (fleece, wetting), steep and compact (~30°) to limit oxidation.
- Backfill in original order; clay plugs (Tonriegel) at intervals/slope changes to stop longitudinal drainage along the bedding sand; buoyancy (weights/sand-geotextile body) with GEO.
- No deep loosening; re-wetting; surplus peat to renaturation/compost works.
- Season: cool season (less mineralisation, but trafficability only on mats).

## 11 Typical failure modes (and what they cost)
Stripping wet loam in October → structural damage, landowner claims, deep loosening ×2 · windrows driven on or > 2 m → anaerobic topsoil, yield loss claims · sidebooms off-road → ruts > 30 cm, stop order · haul road removed late → compaction under mats, extra loosening · mixed topsoil/subsoil in backfill → stony fields, re-work · drains not surveyed → wet fields years later, unit-rate exposure on connections (evidence: 2.3 × LV quantity) · no baseline photos/penetrometer → contractor pays every claim · recultivation planned after tie-in without a second season → site team for 9 extra months (evidence: 1.9 % reinstated at mechanical completion).
