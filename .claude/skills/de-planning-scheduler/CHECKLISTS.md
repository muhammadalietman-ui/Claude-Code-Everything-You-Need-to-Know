# CHECKLISTS – Planning engineer (PLN)

## 1 Tender review (Angebotsphase) – tick and record source
- [ ] Contract start (fixed / call-off §5 Abs.2 VOB/B), Vertragsfristen, Einzelfristen, Abnahme date
- [ ] Penalty rate per WD, cap, on which Fristen; bonus/Beschleunigungsvergütung
- [ ] Required schedule deliverables with the bid (Bauzeitenplan, Bauablaufplan, Personal-/Geräteeinsatzplan, method statement) and after award (baseline XER within … weeks, update rhythm, look-ahead, S-curve)
- [ ] Schedule as award criterion? Weighting?
- [ ] Windows: species (breeding, amphibians, bats, fish), felling, archaeology, harvest, road closure, school holidays, test-water low-flow, tie-in shutdowns
- [ ] Permits and lead times: land/Besitzeinweisung, WHG, VAO, §5 GasHDrLtgV notice, BaustellV Vorankündigung, crossing agreements
- [ ] Free-issue materials: delivery plan, call-off, storage
- [ ] Soil-protection concept: stop rule, haul-road obligation, BBB release procedure
- [ ] Working-time limits (night, Sunday, noise), access restrictions
- [ ] LV time-related items (Vorhalten, Stillstand, Bereitstellung, Wasserhaltung Betrieb) vs. programme
- [ ] Interfaces: other lots/contractors, operator works, utility diversions by third parties
- [ ] Weather "normal at bid" defined? If not → own basis memo + RFI

## 2 Schedule quality gate (before any release)
| Check | Target |
|---|---|
| Activities without predecessor or successor (excl. start/finish) | 0 |
| Leads (negative lags) | 0 |
| Lags | ≤ 5 % of relations, each reasoned (distance/QA) |
| FS share of relations | ≥ 90 % (linear SS+FF pairs documented as exception) |
| Hard constraints | ≤ 5 % of activities; only contract dates and window FNLT |
| High float (> 44 WD) | ≤ 5 % of incomplete activities, else missing logic |
| Negative float | 0 at baseline |
| Durations > 44 WD | ≤ 5 % (excl. LOE, hammocks, windows) |
| Critical path | continuous from start to contract milestone; explained in 5 lines; longest-path test |
| Calendars | each activity on the right calendar (std / soil / weld / 24 h / window) |
| Resources | all work activities loaded; histogram peak plausible (peak/avg 1.4–1.8) |
| MH/m | within ± 15 % of benchmark/evidence or explained |
| IDs | stable, section/km coded; activity codes SPRD, SECT, OPS, RESP, OZ filled |
| TILOS | slopes of the same section do not cross; windows visible; open-trench ≤ limit |
| Risk | P50/P80 stated for contract milestones |

## 3 Baseline submission (after award, LOD 300)
- [ ] Contract-compliant WBS and level; narrative (basis memo) with rates, calendars, assumptions, float statement
- [ ] Calendars incl. weather/soil allowance shown explicitly (the §6 Abs.2 Nr.2 reference)
- [ ] Resource and cost loading, S-curve, cash-flow
- [ ] Procurement and submittal activities (WPS, VZP, permits, isometrics) with review times
- [ ] Client hold points as activities (surveys, releases, witnesses)
- [ ] XER + PDF + TILOS; baseline frozen copy archived (never overwritten)

## 4 Monthly / two-weekly update
- [ ] Data date set; actual start/finish and remaining durations from daily reports and survey
- [ ] Progress by quantity (m, welds) not by %; earned value / BEI
- [ ] Changes logged (logic, durations, new activities) with reason
- [ ] Critical path and float trend vs previous update; new near-critical paths
- [ ] Look-ahead 3 weeks with constraints (permits, releases, materials, BBB forecast)
- [ ] Delay events → notice status, TIA performed?

## 5 Behinderungsanzeige (VOB/B §6 Abs.1) – same day, in writing
- [ ] Date/time event noticed; location (km, section); affected activities (IDs)
- [ ] Cause and the client sphere (§6 Abs.2 Nr.1 a/b/c) – facts only
- [ ] Hindering effect: crews/plant idle or diverted, expected duration if known
- [ ] Mitigation taken (§6 Abs.3); request for instruction/decision
- [ ] Evidence attached: daily report, photos, BBB protocol, DWD data, correspondence
- [ ] Reservation of time and cost; Abmeldung (end of hindrance) also in writing
- [ ] Copy to LAW, EST, subcontractors (back-to-back notices)

## 6 Delay claim (Bauzeitnachtrag) file
- [ ] Baseline (consistent with Urkalkulation) and updates archived
- [ ] Per event: cause → effect chain → TIA fragnet → time effect → §6 Abs.4 additions (restart, season)
- [ ] Own delays and concurrency separated; float consumption shown
- [ ] As-planned vs as-built summary chart (TILOS) for presentation
- [ ] Cost: time-related cost per week (BGK), idle crews/plant (from contract price shares for §642), acceleration cost if ordered (§2 Abs.5/6)
- [ ] Notice compliance table (event, notice date, ends date)

## 7 PLN board file template (mandatory every tender)
`engineering_board/PLN/`:
1. `PLN_engineering_basis.md` – sections: 1 Scope & quantities · 2 Contract periods & windows · 3 Spread concept · 4 Productivity table (op × section: rate low/base/high, crew, MH, source) · 5 Calendars (per month table) · 6 Logic & buffers (lags, open trench) · 7 Critical path & float · 8 Resources (histogram, peak, MH/m calibration) · 9 Risk (P50/P80) · 10 Options/acceleration (€/WD) · 11 Time-related cost · 12 VOB/B §6 position & notice plan · 13 Open points/RFIs.
2. `PLN_calcs.xlsx` – sheets as in SKILL.md §2; inputs yellow; recalc with LibreOffice headless → 0 errors.
3. `PLN_activity_engineering.json` – one object per schedule activity in scope (board schema: engineering_inputs, design_checks = schedule checks with status OK/CHECK/RFI, method_steps, crew_plant_notes incl. rate & MH, drawings_documents, hold_points, quality_records, interfaces, risks, open_points).
4. `PLN_clash_inputs.json` – with float impact (WD) and €.
5. `PLN_deliverables.json`, 6. `PLN_cost_inputs.json`, 7. `PLN_schedule_changes.json` (board decisions → model, re-run).
In the LOD 400–700 stage PLN also writes `LOD/PLN/PLN_lod.json` for schedule activity families (look-ahead, updates, as-built schedule data requirements).

## 8 LOD ladder – PLN deliverable content
| LOD | Content |
|---|---|
| 100 (tender) | Tender programme (bar chart + TILOS), basis memo, productivity table, calendars, critical path narrative, histogram, MH/m check, P50/P80, options |
| 200 (basic) | WBS/code structure, procurement & permit schedule, resource plan, cash-flow |
| 300 (detailed, baseline) | P6 baseline XER + TILOS, method-linked durations, calendars as agreed with BBB/ENV, hold points as activities, submittal schedule, risk register linked |
| 400 (execution) | 3-week look-ahead with constraint log, weekly/monthly updates, progress per km/weld, BEI, histograms actual vs plan, Behinderungsanzeigen + TIA, recovery schedules |
| 500 (as-built) | As-built schedule (actual dates per activity/km), stop-day register, delay analysis report, as-built TILOS, productivity actuals (m/WD, MH/m) for the company benchmark database |
| 600 (commissioning) | Test/drying/commissioning sequence, handover milestones, punch-list schedule |
| 700 (O&M) | Reinstatement/aftercare schedule (Zwischenbewirtschaftung, warranty inspections), recurring inspection calendar handed to client |

## 9 Hold points (planning)
Baseline acceptance by client · monthly update acceptance · BBB daily release (soil calendar) · archaeology section release · client survey before backfill · test witness · drying acceptance · tie-in shutdown confirmation. Hindrance notices are never a hold – immediate.
