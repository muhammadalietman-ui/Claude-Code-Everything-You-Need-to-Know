# CHECKLISTS – estimator (EST)

Tick each line; anything open becomes an action, an RFI (DE/EN, HOLD) or an [ANNAHME] in `EST_engineering_basis.md`.

## 1. Tender review – contract and commercial frame (day 1-3)
- [ ] Procedure (open/negotiated, SektVO/VgV/VOB/A EU), award criteria, Nebenangebote allowed, bid validity (Bindefrist)
- [ ] Required forms: EFB 221 or 222, 223 (with bid or on request), 225/225a, Nachunternehmerverzeichnis, Eigenerklärungen; GAEB format (X83 in → X84 out)
- [ ] Price base date, fixed-price period, escalation clause (Stoffpreis, Lohn, index, threshold, Selbstbehalt)
- [ ] Execution period, milestones, penalties (rate/day, cap ≤ 5 % per AGB case law), bonus
- [ ] Securities: performance (≤ 5 %), warranty (≤ 3 %), advance payment bond, cash retention, form (Bürgschaft auf erstes Anfordern?)
- [ ] Payment terms (§ 16 VOB/B or deviating), invoicing cycle, Aufmaß procedure
- [ ] Insurance requirements (CAR, TPL sums, deductibles), liability caps
- [ ] Free-issue items (pipe, bends, weights, valves, cable): handover point, storage, insurance, damage responsibility
- [ ] Client AVB deviations from VOB/B (variation pricing, Stundenlohn, quantity clause § 2 Abs. 3 excluded?)
- [ ] Wage/tariff region, posted-worker rules, minimum wage, SOKA

## 2. LV and scope review
- [ ] Every OZ classified (Grund/Bedarf/Wahl/Zulage/Pauschal/Vorhalte/Stundenlohn/Standby); "nur EP" items marked
- [ ] Each OZ mapped to WBS, schedule activity and make/buy package
- [ ] Quantity check on top-20 € items (re-measured; Δ recorded)
- [ ] Nebenleistung vs. Besondere Leistung check (DIN 18299 + ATV Abschnitt 4) for: dewatering, shoring, haul roads, plates, standby, traffic, disposal, survey, documentation, testing water, drying, archaeology, UXO, ecology, recultivation follow-up
- [ ] Missing scope list → RFI + priced assumption or Nachtragspotential
- [ ] Standby/stop-day positions exist? If not → BGK EV + RFI
- [ ] BGK checklist for linear sites (below) complete

### BGK checklist – linear sites
Staff: PM, site managers, section engineers, Poliere, welding coordinator, QA/QC, NDT supervision, HSE, SiGeKo (if contractor), environment/soil interface, archaeology liaison, survey, logistics, QS/commercial, document control, IT · **Indirect wage labour** (drivers, fuel, mechanics, storemen, flagmen, security, cleaning, standby crews) · Camps/lodging (if not in Lohnnebenkosten) · Offices + welfare (main + satellites), sanitary, power, water, IT/telecom · Pipe yards (rent, gravel, fencing, lighting, security, restoration) · Fuel station, wash-down, waste · Vehicles and crew transport · Small tools, consumables, PPE · Survey equipment · QA lab/tests · HSE equipment, first aid, rescue equipment · Haul-road maintenance and plates/mats beyond LV · Temporary drainage · Insurance (CAR/TPL), bonds (Aval), finance cost · Permits/fees not by client · Mob/demob of NU not in rates · Stop-day EV, weather protection (tents) · Escalation where not in rates · Tail-end team to acceptance and recultivation year.

## 3. Resource-rate check
- [ ] Tariff table and steps for the execution period; posted-crew share; Sozialkosten build-up documented
- [ ] APSL per crew; Polier inclusion explicit
- [ ] Staff rates from payroll (not only benchmarks); expat packages
- [ ] Plant: BGL edition named (2020 vs 2025); market hire vs BGL AVR ratio; fuel price and consumption; operator in Lohn
- [ ] Materials delivered, waste %, escalation key
- [ ] NU quotes levelled (scope, mob, standby, disposal, supervision, payment terms, § 48b, § 13b); ≥ 2-3 quotes per major package or confidence D

## 4. Calibration gate (mandatory, see METHODS §6)
- [ ] Total MH/m vs class band and evidence: within ±10 %
- [ ] Own direct / indirect / NU split; indirect ≥ 30 % of own direct
- [ ] Machine-hours/m
- [ ] Outputs per operation vs PRODUCTION_RATES §7 (and vs PLN schedule, same table)
- [ ] Weld repair rate, stop days, dewatering length assumptions vs evidence
- [ ] Duration × time-related BGK consistent with schedule incl. tail

## 5. Top-down gate
- [ ] €/m vs class band (pipe free-issue stated)
- [ ] Owner-level benchmark escalated (EHB, NEP/FNB) and contractor share applied
- [ ] Cost-type mix and BGK % within bands; deviations explained
- [ ] Bridge to previous estimate / management expectation written (not forced)

## 6. Pre-submission QA
- [ ] Σ EP × Menge = AS = X84; rounding < 0.01 %
- [ ] EFB 221 ↔ 223 ↔ workbook consistent; Verrechnungslohn ≤ ~1.6 × APSL
- [ ] No 0.00/0.01 € or "enthalten" without LV basis; Bedarfspositionen at true cost
- [ ] EP outliers (> 2× or < 0.5× own cost) reviewed for Mischkalkulation/Mengenspekulation risk
- [ ] Risk register quantified; Monte Carlo P50/P80; EV carried once; contingency decision recorded
- [ ] Escalation per resource; no overlap with Formblatt 225 or re-levelled rates
- [ ] Cash-flow curve, peak negative cash, finance cost
- [ ] Assumptions, exclusions, qualifications (bid letter) – checked by LAW for exclusion risk (Änderung der Vergabeunterlagen!)
- [ ] Urkalkulation sealed and deposited as required
- [ ] Confidentiality: nothing client-specific outside the private folder

## 7. Nachtrag (variation) checklist
- [ ] Basis: § 2 Abs. 3 / 5 / 6 / 8, § 6 Abs. 6, § 642 BGB, § 650b/c BGB
- [ ] Announcement before execution (§ 2 Abs. 6); Behinderungsanzeige (§ 6 Abs. 1) in writing
- [ ] Reference OZ and Urkalkulation elements; Δ quantities/resources; time impact
- [ ] Price method stated (Preisfortschreibung or actual costs + surcharges); evidence attached (Ist-Kosten, Stundenzettel, invoices)
- [ ] NU flow-down (back-to-back) priced
- [ ] Submission, follow-up, 80 % rule (§ 650c Abs. 3 BGB) where applicable

## 8. Cost control and close-out
- [ ] Arbeitskalkulation: Urkalkulation re-sorted to cost codes, NU awards replacing estimates, Δ shown
- [ ] Monthly: earned value (quantities × EP), cost to date, EAC, variance by package, Nachtrag log, risk update
- [ ] Stundenlohn and standby records signed daily
- [ ] Nachkalkulation: actual MH/m, outputs, repair rates, BGK %, NU %, €/m → anonymised into PRODUCTION_RATES

## 9. Deliverables by LOD (EST)
| LOD | Deliverable | Content / acceptance criteria |
|---|---|---|
| 100 | Urkalkulation + EFB 221/222/223, risk register, calibration, top-down bridge, cash flow, RFIs | quality gate SKILL §5 passed |
| 200 | Budget per WBS/cost code | aligned to P6 WBS; each OZ mapped |
| **300** | **Arbeitskalkulation** (working estimate) | NU award values in; cost codes; productivity baseline per operation; BGK per month; earned-value baseline; Nachtrag templates; risk register owners |
| **400** | **Execution cost control** | monthly cost/forecast report (EAC, CPI), Nachtrag prices with evidence, Stundenlohn records, escalation claims (Formblatt 225 calculations), delay cost calculations |
| **500** | **Nachkalkulation / final account** | final quantities × EP reconciled with Aufmaß, all Nachträge settled or listed, cost vs. Urkalkulation per package, BGK actual vs plan |
| **700** | **Lessons-learned database** | anonymised Kennzahlen: MH/m (direct/indirect/NU), machine-h/m, outputs per operation, repair rates, stop days by month, BGK %, NU %, €/m by class; fed into PRODUCTION_RATES and the calibration table |
