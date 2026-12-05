# CHECKLISTS – Survey, Aufmaß and quantities (SUR)

## 1 Tender review (LOD 100–300)
- [ ] X83/xlsx imported; positions counted by type (Normal, Bedarf, Wahl, Zulage, Pauschal, Stundenlohn); OZ structure and units recorded for X84.
- [ ] Measurement clause read for every position; unit vs clause consistent; Vorbemerkungen/ZTV/BVB measurement rules extracted.
- [ ] Geometry sources listed and ranked (CAD axis, longitudinal section, route sheets scans → georeferenced, crossing register, geotech HB table, dewatering concept, soil-protection plan, DGM1, ALKIS).
- [ ] Chainage model built; trench RQ, HB layers, GW, crossings, road types per segment.
- [ ] MTO done for every SUR-scope position; confidence A/B ≥ 70 % of value.
- [ ] Deviation list |Δ| ≥ 10 % with € effect; gross + and − reported separately; handed to EST and LAW.
- [ ] Rule-ambiguity list with € spread (driven vs visible, per pit vs per drive, route vs per duct, grid vs ground).
- [ ] Time-related items checked against the schedule.
- [ ] RFIs drafted DE/EN; documents missing (survey spec, CAD standard, drain cadastre, Anlage per sheet) requested.
- [ ] Survey cost line (crews, Aufmaß engineer, CAD/GIS, drone, kit, vehicles) in BGK/EKT.
- [ ] X84 export check: OZ, units, quantities, texts unchanged; all prices filled; Bedarfspositionen treatment per LV.

## 2 Aufmaßplan (agree with the client before start, VOB/B §14(2))
- [ ] Per OZ family: unit, method (theoretical profile / survey / tickets / logs), evidence, who measures, frequency, signature, X31 structure.
- [ ] Hidden works list with hold points: soil exchange, bedding, sheet piles, wells/drains, weights, ducts, drains repaired, crossings, pit depths.
- [ ] Time items: start/stop definition, daily log template (pump hours, plant days, traffic management).
- [ ] Billing lengths: ground length, chainage reference, exclusions (trenchless, stations).
- [ ] Dispute process: note on sheet, 5-day resolution, escalation to site management.

## 3 Pre-start (survey)
- [ ] Reference frame confirmed (ETRS89/UTM zone, DHHN2016, GCG2016); transformation documented; no DHHN92 mix.
- [ ] Control network: ≥ 2 points/km outside the strip, tied to ≥ 3 official points, adjusted, report submitted, client acceptance (hold point).
- [ ] Rover/total-station calibration certificates; SAPOS access per Land; check point procedure (2 known points daily).
- [ ] Operator point codes, layers, attribute list and file formats loaded on controllers.
- [ ] Boundary marks in the strip recorded (photos + coordinates) and protected; re-establishment process with ÖbVI.
- [ ] Existing utilities marked from operator plans; detection/trial holes logged.
- [ ] Urgelände (drone/RTK) completed and accepted before stripping (hold point).
- [ ] Mining areas: Markscheider data agreement, epochs, control outside trough.

## 4 Hold points and ITP (survey/Aufmaß)
| # | Hold / witness point | Evidence | Who signs |
|---|---|---|---|
| H1 | Control network acceptance | network report | client survey dept. |
| H2 | Urgelände before topsoil stripping | DTM + check points + sections | client + contractor |
| H3 | Setting-out of axis/strip/pits | protocol | site manager |
| H4 | Hidden works before covering | Aufmaß sheet, photos, coordinates | client site supervision |
| H5 | As-built crown/weld/cover before backfill | as-built points, cover check (95 % rule) | client survey or witness |
| H6 | Sheet-pile/well/drain log before extraction/removal | logs | client |
| H7 | Test-section profile before filling | longitudinal profile, high/low points | PIP + client |
| H8 | Reinstatement area survey | DTM after, area per land use | client + landowner/BBB |
| H9 | Final as-built dataset | GW 130-type QA report | client GIS |

## 5 As-built attributes per weld/feature (gas; adapt for water)
- [ ] Weld no., joint nos. both sides, heat/pipe no., wall thickness, grade, coating type, FJC type.
- [ ] X, Y (ETRS89/UTM), Z crown (DHHN2016), chainage, offset from design axis.
- [ ] Terrain Z and cover; groundwater/peat flag.
- [ ] Bends (type, angle, radius), fittings, valves, insulating joints, CP posts and cables, markers, weights (type, position), anchors, casings, crossings (object, angle, clearance to third-party lines), ducts and couplers/handholes, drains crossed.
- [ ] Survey date, method, σ, surveyor, photo ID.
- [ ] Tolerances (typical operator): position ±5 cm, height ±3–5 cm [verify operator spec].

## 6 Acceptance / close-out
- [ ] Final Aufmaß complete, all sheets signed; disputes listed with value.
- [ ] Schlussrechnung within VOB/B §14(3) deadline; prüfbar (calculations, drawings, X31).
- [ ] As-built drawings and GIS dataset accepted; pipe tally closed (issued = laid + cut-offs + returned).
- [ ] Markers, CP posts, boundary marks re-established and surveyed.
- [ ] Lessons: actual vs MTO per item → update PRODUCTION_RATES calibration.

## 7 LOD deliverable content
| LOD | SUR deliverables | Content / acceptance criteria |
|---|---|---|
| 300 (tender) | MTO with confidence; deviation and §2(3) list; rule-ambiguity list; RFIs; survey & Aufmaß concept; survey cost line; X84 check | every SUR position: eng_qty, rule, source, conf, Δ %; ≥ 70 % value A/B; calcs with inputs/formula/result/margin |
| 400 (execution design / mobilisation) | Absteckpläne, control-point list + network report, Urgelände DTM report, Aufmaßplan signed, as-built data model + templates, X31 structure | accepted by client survey dept.; σ achieved documented |
| 500 (construction records) | weekly Aufmaß + X31, deviation reports, as-built per weld, cover reports, pipe tally, hidden-work registers, Bestandspläne per sheet | sheets signed ≤ 2 days after work; backlog ≤ 1 day |
| 700 (handover/operation) | final as-built dataset (operator GIS, GW 120/GW 130 QA), final Aufmaß, Schlussrechnung support, Markscheider/authority handover, warranty survey (settlement, reinstatement) | QA error rate < 1 %; client acceptance certificate |
