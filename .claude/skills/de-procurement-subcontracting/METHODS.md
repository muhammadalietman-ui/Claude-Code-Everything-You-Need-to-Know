# METHODS – Procurement & subcontracting working methods

All values are generic German market practice 2025/26. Project numbers come from the private folder only. [ANNAHME] = assumption; [verify] = not confirmed from a primary source.

---

## 1. Package strategy (Paketbildung)

### 1.1 Split criteria (score each candidate split)
| Criterion | Split into own package when … | Keep combined when … |
|---|---|---|
| Market structure (same supplier group?) | a distinct supplier group exists (DVGW W 120 well drillers vs. earthworks firms) | the same firms do both (haul road + yard gravel) |
| Interface count | split removes a design/responsibility interface? No → keep | pit + shoring + drive by one NU = single responsibility |
| Critical path | package drives a milestone (trenchless, dewatering, NDT, FJC) → separate, early award | non-critical service work |
| Value | ≥ €100 k or ≥ 3 % of buy value | < €25 k → frame order / call-off |
| Qualification | special certificate (GW 302, ISO 9712, §34a GewO, archaeology licence) | general civil |
| Tax/social status | §13b/§48 status or SOKA scope differs (supply vs. construction, GaLaBau vs. Bau) | same status |
| Season/window | seasonal (felling 01.10–28.02, recultivation autumn) | all-year |
| Risk transfer | risk the NU can control and price (method, productivity) | risk only we control (sequence, access) |

### 1.2 Standard package taxonomy (use these codes in every project to avoid numbering clashes)
Codes are fixed; unused codes stay empty. Project registers may add sub-packages `.1/.2`.
| Code | Package | Typical form | Typical share of buy value (gas/water DN 1000+, wet ground) |
|---|---|---|---|
| P-01 | Ecology protection (fences, amphibian/reptile, protective fences 6V) | unit price | < 1 % |
| P-02 | Clearing, forestry felling, stump removal, replanting | unit price, seasonal | 0.5–1.5 % |
| P-03 | Topsoil strip + windrow + reinstatement (labour or full) | unit price per m | 3–6 % |
| P-04 | Haul roads mineral (geotextile + sand/RC), yards | unit price + removal | 8–14 % |
| P-05 | Mats and steel plates (hire + lay) | hire per piece-month + laying | 3–7 % |
| P-06 | Dewatering (wellpoints, wells, horizontal drains, operation 24/7) | install €/m + operation €/set-day + standby | 8–16 % (wet) / 1–3 % (dry) |
| P-07 | Water treatment (Fe, solids), discharge | plant-day + mob | 1–3 % |
| P-08 | Shoring, sheet piling, pits, slide-rail systems | €/m² install/extract + hire €/m²·month + design | 5–10 % |
| P-09 | Auger boring / pipe ramming | set-up per crossing + €/m | 2–4 % |
| P-10 | HDD | design+build lump sum per drive + alternates | 4–8 % per major drive |
| P-11 | Microtunnel / Direct Pipe / pilot pipe | set-up per drive + €/m | 6–12 % |
| P-12 | NDT of girth welds (RT/AUT/PAUT) | €/weld + day rate + Level 3 | 2–3 % |
| P-13 | Field joint coating incl. material, repairs, holiday test | €/joint | 3–6 % |
| P-14 | Pipe haulage yard→ROW, stringing, handling free-issue | €/joint | 2–3 % |
| P-15 | Pressure test, cleaning, drying, calliper/geometry pig | lump sum per section + day rates | 2–4 % |
| P-16 | Field drains reinstatement | unit price | 3–6 % (arable land) |
| P-17 | Cable ducts supply / jointing / calibration & pressure tests | unit price | 1–2 % |
| P-18 | Cathodic protection, test posts, AC mitigation, markers | unit price + lump sum stations | 0.5–1.5 % |
| P-19 | Valve-station civil, concrete, fence, gravel | lump sum per station | 2–4 % |
| P-20 | Archaeology (firm) and archaeology plant support | day rates + unit | 1–3 % |
| P-21 | UXO survey/clearance support | day rates + €/m² | 0–2 % |
| P-22 | Survey: setting-out, as-built, Aufmaß | day rate + €/km | 1.5–2.5 % |
| P-23 | Traffic management, asphalt reinstatement | lump sum per site + unit | < 1 % |
| P-24 | Soil/waste transport and disposal (EBV/DepV) | €/t by class | 0.5–3 % |
| P-25 | Recultivation, deep loosening, seeding, follow-up | €/m² or €/m | 2–4 % |
| P-26 | Lab: compaction tests, soil/water analytics | unit price | < 1 % |
| P-27 | Condition survey (Beweissicherung) buildings/roads | lump sum + unit | < 0.5 % |
| P-28 | Site offices, camps, accommodation, guarding (§34a), fencing | monthly rates | 2–4 % |
| P-29 | Plant hire (dry/operated), sidebooms, vacuum lifters | rates per month/hour | variable |
| P-30 | Bulk materials (bedding sand, gravel, geotextile) | €/t delivered, frame | 1–3 % |
| P-31 | Concrete weights / ballast | €/piece delivered | 0.5–2 % |
| P-32 | Welding consumables and gases | frame order | 0.5 % |
| P-33 | Valves, fittings, bends, insulating joints, pig traps (if not free issue) | PO with TPI | project-specific |
| P-34 | Line pipe (if not free issue) | PO, mill slot | project-specific (largest) |
| P-35 | MV/telecom cable, micro-ducts | PO | 0.5–2 % |
| P-36 | Specialist engineering (HDD design, shoring statics, AC study) | lump sum | < 1 % |
OWN-01 mainline pipe (bend, line-up, weld, lower, tie-in) · OWN-02 mainline civil (trench, bed, backfill) · OWN-03 site establishment · OWN-04 station piping – default make.

### 1.3 Package register fields (minimum)
`code, scope, OZ list (+% partial), non-LV lines, key quantities, contract form, pricing basis, qualification, bidder profile, bidders target, lead time (wk), ROS, award by, wave, budget low/base/high, grade A–D, source, sub MH, tax 13b/48b, SOKA scope, critical (Y/N), risks, linked RFI/clash`.

---

## 2. Make-or-buy
Score each candidate (1 = favours buy, 5 = favours make); **make if weighted ≥ 3.5**, buy if ≤ 2.5, between → price both.
| Factor | Weight | 1 (buy) | 5 (make) |
|---|---:|---|---|
| Core competence / client requires own performance | 0.25 | specialist trade | welding, line-up, lowering-in, tie-in |
| Control of critical path | 0.20 | off-path | drives the spread |
| Own resources available (crews, plant) | 0.15 | none | idle own capacity |
| Cost (own build-up vs. market) | 0.15 | market ≥ 10 % cheaper | own ≥ 10 % cheaper |
| Qualification/certification held | 0.10 | not held | held |
| Liability/compliance load | 0.10 | low (supply) | high chain liability if bought |
| Market capacity | 0.05 | ample | scarce |
Hard rules: client own-performance clause; weld quality owner = the GW 301/ISO 3834 holder; a package that only we can sequence (tie-ins) stays own.

---

## 3. Bid levelling (normalisation) – Preisspiegel
Steps (document each in the CBE sheet):
1. **Scope alignment** – same LV extract, same quantities; bidder's alternative quantities in a separate column.
2. **Arithmetic check** – EP × qty = GP; total; Nachlass applied once; correct errors per VOB/A §16c logic (unit price governs) [ANNAHME for private procurement].
3. **Missing items (Lücken)** – add at the highest qualified unit price (ranking) / median (budget). Mark as plug.
4. **Exclusions and assumptions** – price each: diesel/energy, water, power, accommodation, travel, mob/demob, site facilities, survey, testing, waste, permits, standby, weekend/night premiums, overtime.
5. **Time-related costs** – convert to the planned duration (hire months, operation days, standby days from PLN/BBB forecast).
6. **Commercial deviations** – price them:
   - payment term: Δ cost = Value × i × Δdays/365 (i = financing rate, 6–8 % [ANNAHME]);
   - retention/security: cost of bond ≈ 0.5–1.5 %/yr of bonded amount; unsecured exposure counted as risk;
   - escalation clause asked: expected escalation × indexed share;
   - validity shorter than award date: risk of re-pricing (+3–8 %).
7. **Risk loading** – quantity sensitivity ±20 % on key unit items; lump sums → assume claim at implied rate.
8. **Evaluated price** = GP corrected + plugs + exclusions + time-related + commercial deviations + risk loading.
9. **Statistics** – median, spread (max/min), each bid as % of median; abnormally low if < 85 % of median or > 20 % below next.

Formula summary: `EvalPrice_i = Σ(EP_ij × Q_j) + Σ plug_k + Σ excl_m + Σ (rate × duration) + Σ comm_dev + risk_i`.

---

## 4. Scoring models (award decision)
- **Pass/fail first:** compliance pack, qualification certificates, HSE (SCC/LTIF), capacity, schedule compliance. Fail = out, regardless of price.
- **Price score (inverse proportional):** `S_p = 100 × P_min / P_i`.
- **Linear with floor (more discriminating):** `S_p = 100 × max(0, 1 − (P_i − P_min)/(k × P_min))`, k = 0.5 → a bid 50 % above min scores 0.
- **Technical score** (0–100): method/plant 30, key staff 20, references (same DN/method/ground) 20, schedule/capacity 15, quality/HSE 15.
- **Weights:** routine trades 80/20 price/tech; critical specialist (HDD, DP, dewatering, NDT, FJC) 60/40; supplies 90/10.
- **Total:** `S = w_p × S_p + w_t × S_t`; tie (< 2 points) → lower risk wins.
- Sensitivity: show if a ±5 % price change or a ±10-point technical change flips the ranking.

---

## 5. Negotiation (Vergabeverhandlung)
1. Prepare per bidder: normalised gaps, clarification list, **target** and **walk-away**.
   - `Target = min(P_lowest × 0.95 ; median × 0.90)`, but ≥ own build-up × 0.95 (below = unsustainable, claim risk).
   - `Walk-away = 2nd-best evaluated price` or own build-up × 1.05 when make is possible.
2. Order: technical clarifications → scope closure → commercial terms → price last.
3. Levers (in order of value to NU): continuity/follow-on volume, payment days, advance against bond, plant reservation fee, reduced retention vs. bond, programme certainty, site facilities provided by us, material supplied by us (cheaper bulk), quantity bands.
4. Ask for **unit-price** reductions on high-quantity items, not lump-sum Nachlass (Nachlass on total distorts variation prices).
5. Max two rounds; best and final offer (BAFO) in writing with validity.
6. Record: Verhandlungsprotokoll signed by both, lists every agreed deviation; one copy to the subcontract manager.

---

## 6. Lead time back-cast and expediting
`Order date = ROS − (transport + inspection/FAT/docs + manufacturing lead + approval of vendor docs)`; `Enquiry start = Order date − (RFQ 2–3 wk + TBE/CBE 2 wk + negotiation 1–2 wk + internal approval 1 wk)`.
If enquiry start < contract award → options: (a) LOI/reservation fee at award, (b) client free issue/early order, (c) pre-award order with cancellation cap, (d) re-sequence (install item later), (e) alternative supplier/stock item, (f) price premium for expedite.
Expediting cadence: critical (≥ 20 wk) bi-weekly status, milestone list (PO ack, material ordered, mill/forging, heat treatment, NDT, coating, FAT, release note, shipping); TPI hold points per DIN EN 10204 3.2.

---

## 7. Escalation and indices
- **Stoffpreisgleitklausel (Formblatt 225 logic):** `Δ = (I_t / I_0 − 1) × Basiswert × Menge`; Selbstbehalt 10 % of Δ, at least the Bagatellgrenze; only listed materials; index = Destatis Erzeugerpreisindex GP code; I_0 = month of bid opening, I_t = month of installation/delivery.
- **Wage escalation (Lohngleitung):** `Δ = Lohnanteil × (L_t/L_0 − 1) × value of work executed`. Bau tariff rises in April each year; NU fixed prices to completion should contain ≈ 3–4 %/yr wage risk [ANNAHME].
- **Energy (dewatering, treatment):** diesel by Destatis GP 19 20 26 [verify code] or provide fuel ourselves.
- **Rule:** an NU escalation clause is acceptable only if the main contract gives the same index, base month and threshold (back-to-back); otherwise convert to a fixed risk allowance.

---

## 8. Compliance-liability exposure (Auftraggeberhaftung)
`Exposure ≈ H × (W_net,min + W_gross × r_SOKA + W_gross × r_SV)`
H = NU labour hours; W_net,min = net minimum wage liability (AEntG §14/MiLoG §13), W_gross = actual gross wage, r_SOKA ≈ 0.198 (West, 07/2026), r_SV ≈ 0.40 (employer + employee social security [ANNAHME]). SV part falls away if the NU is PQ-listed (§28e Abs. 3b SGB IV) or due diligence proven; minimum-wage and SOKA parts never fall away → protect by monthly certificates, staff lists, withholding right, indemnity, security.
§48 EStG: withhold 15 % of the gross consideration (incl. VAT, also where §13b applies [verify BMF letter]) when no valid certificate at payment.

---

## 9. Standby and stop-day normalisation
`Standby_day = Σ(plant_rate × h_paid × f_plant) + Σ(labour_rate × h_paid)`; client basis often 8 h, 80 % plant, no weekends. NU standby must be ≤ client basis. Uncovered cost = (NU standby − client basis) × forecast stop days × crews.

---

## 10. Worked examples

### WE-1 Top-down check of the buy value (DN 1000 gas, wet ground)
Calibration evidence (anonymised, 29.4 km DN 1000 / 100 bar line, closed dewatering on ≈ 70 % of route): 17,900 MH/km total; subcontractor share 47.1 % of all MH (57.8 % of direct); buy value €37.6 M / 262.7 k sub MH = **€143 per sub MH** (all-in sub price incl. plant and material).
New 40 km line, similar ground: total MH = 40 × 17,900 = 716 k (±15 %); sub MH = 0.47 × 716 k = 337 k; buy value = 337 k × €143 = **€48.2 M** (range €41–55 M).
Check: if bottom-up buy value < €41 M → look for missing packages (NDT, FJC, haulage inside own recipes; archaeology support; dewatering operation duration). Margin: bottom-up must be within ±15 % or explained.

### WE-2 Normalising three dewatering bids
LV extract: wellpoints install/remove 15,000 m; operation 6,000 set-days; treatment 2 plants × 300 d = 600 plant-days; discharge line 9,000 m.
| Item | A | B | C |
|---|---:|---:|---:|
| Install 15,000 m | 42 → 630,000 | 38 → 570,000 | lump sum 3,200,000 |
| Operation 6,000 set-d | 260 → 1,560,000 | 230 → 1,380,000 | in LS |
| Treatment 600 d | 1,100 → 660,000 | 950 → 570,000 | in LS |
| Mob/demob | 85,000 | 60,000 | in LS |
| Discharge line 9,000 m | missing → plug 6.50 (highest qualified) = 58,500 | 6.50 → 58,500 | in LS |
| Diesel (excluded by B: 45 l/set-d × €1.40) | incl. | 378,000 | incl. |
| **Evaluated** | **2,993,500** | **3,016,500** | **3,200,000** |
Sensitivity operation +20 % (1,200 set-d): A +312,000 → 3,305,500; B +276,000 + 75,600 diesel → 3,368,100; C: lump sum would be claimed as variation – request unit breakdown, otherwise not comparable. Result: A and B within 0.8 %; C 6.9 % above A and carries quantity risk → C needs breakdown or is ranked last.

### WE-3 Weighted award score (critical package, 60/40 would be standard; here 70/30 shown)
Price scores S_p = 100 × 2,993.5 / P_i: A 100.0; B 99.2; C 93.5. Technical: A 72, B 88, C 80.
Total (70/30): A = 70.0 + 21.6 = **91.6**; B = 69.5 + 26.4 = **95.9**; C = 65.5 + 24.0 = **89.5** → B recommended. Sensitivity: B stays first unless its price rises > 6 % or technical score falls below 74. With 60/40: A 88.8, B 94.7, C 88.1 – same order.

### WE-4 Long-lead back-cast: DN 1000 PN 100 ball valves
ROS at valve station 20.04.2026. Lead: manufacture + FAT 52–60 wk [ANNAHME, verify by RFQ], vendor-doc approval 2 wk, transport 2 wk → 64 wk → **latest PO 27.01.2025**; enquiry + evaluation + approval 6 wk → **enquiry start 16.12.2024**. Contract award planned 31.03.2025 → **9 weeks short**. Options: LOI with reservation fee at bid (cost ≈ 1–3 % of PO), client free-issue request (RFI), or move valve installation after the tie-in readiness date with temporary spool. Margin: none → critical.

### WE-5 Material escalation on sheet piles left in ground
2,000 m² × 130 kg/m² = 260 t; Basiswert €950/t; index at bid 160.0, at delivery 176.0 → +10.0 %.
Δ = 0.10 × 950 × 260 = €24,700; Selbstbehalt 10 % = €2,470 → adjustment **€22,230**, payable if above Bagatellgrenze. If the main contract has no clause → NU must quote fixed; carry €24.7 k as risk (or buy steel at award).

### WE-6 Compliance exposure of one earthworks NU
24 workers × 8 months × 170 h = 32,640 h. Net minimum-wage part ≈ €10.0/h → €326,400; SOKA 19.8 % of €24/h gross → €155,105; social security 41 % of €24/h → €321,178. **Total ≈ €0.80 M** on a €2.0 M package (40 %). NU PQ-listed → SV part exculpated → €0.48 M remains. Mitigation: monthly SOKA/KK/BG certificates, staff lists vs. access log, 5 % withholding right, indemnity. §48: net invoice €1.0 M (reverse charge) → without valid certificate withhold 15 % × €1.19 M = **€178,500** [verify base incl. §13b VAT].

### WE-7 Standby mirror
NU crew: 2 excavators (plant €60/h each), 1 dumper (€45/h), 3 workers (€52/h). NU quote: 10 h at 100 %: (165 × 10) + (156 × 10) = **€3,210/day**. Client basis 8 h, plant 80 %: 165 × 8 × 0.8 + 156 × 8 = 1,056 + 1,248 = **€2,304/day**. Gap €906/day × 25 forecast stop days × 3 crews = **€67,950 uncovered** → negotiate NU to client basis or carry as risk.

### WE-8 Abnormally low NDT bid
Bids €/weld (DN 1000, 100 % RT + UT): 165, 240, 255, 270, 310 → median 255. Bid 165 = 64.7 % of median and 31 % below next → check. Findings: excluded digital film/storage (€18), Level 3 review (€9), travel/accommodation (€22), repair re-shots (7.7 % × €170 ≈ €13) → normalised 227 = 89 % of median → acceptable, ranks first. Weld count 1,950 incl. repairs → evaluated €442.7 k vs. next €468 k.

### WE-9 Negotiation target and walk-away
Own build-up €1.92 M; normalised bids 2.05 / 2.18 / 2.41 M. Target = min(2.05 × 0.95 = 1.948; 2.18 × 0.90 = 1.962) = **€1.95 M**; floor 0.95 × 1.92 = €1.82 M (OK). Walk-away = €2.05 M (lowest as-is). Typical outcome 3–6 % below first bid → expect €1.93–1.99 M; budget at €1.99 M (grade B).
