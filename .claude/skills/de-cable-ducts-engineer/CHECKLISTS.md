# CAB – Checklists

## 1. Tender review (before engineering)
- [ ] All CAB LV items extracted (ducts, sleeves, shafts, cables, joints, tests, CP, IJs, injection/holiday tests, earthing, concept, separation, trial holes) incl. hidden duties in trenchless, pipe and test items.
- [ ] Client-supplied material list (ducts, couplers, cables, CP equipment) and delivery point/time.
- [ ] Operator standards cited but missing → RFI list.
- [ ] Explanatory report: duct count, position in trench, protective strip, parallel lines.
- [ ] CP/AC chapter: design current, ru acceptance, station, test-point plan, interference study status, electrode types.
- [ ] Crossing register parsed: foreign cables, CP-protected lines, HV lines (crossing/parallel), railways (AC/DC), water lines, drains.
- [ ] Soil ρ / groundwater / peat sections (AC corrosion, electrode length).
- [ ] Schedule: test windows, dewatering duration, winter, tie-in dates.
- [ ] Independent quantities vs LV; deltas → cost inputs.

## 2. Pre-start (per section)
- [ ] Method statements approved (duct laying, testing, CP contacts, electrodes, HV work).
- [ ] Coupler procedure trained; photo/GNSS log template; caps on site.
- [ ] Drum plan and drum call-off; drum trailer on haul roads only.
- [ ] Pre-test kit and test crew booked; excavator standby agreed.
- [ ] Construction-phase HV earthing concept approved (if in influence zone).
- [ ] Stud welding/pin brazing procedure + operator qualification + work test.
- [ ] Borehole notifications/permits for electrodes; driller certificate.
- [ ] Locating of existing operator fibre / foreign cables done; trial holes.

## 3. ITP – hold (H) and witness (W) points
| # | Step | Type | Record | Acceptance |
|---|---|---|---|---|
| 1 | Duct bed (partial backfill, stone-free) | W | photo, checklist | no stones > 20 mm in contact [ANNAHME] |
| 2 | Each coupler | W | photo + GNSS + insertion mark | fully inserted |
| 3 | Pre-test per drum section before backfill | **H** | test sheet | no pressure drop / no leak |
| 4 | Warning tape and backfill over ducts | W | daily report | tape ≈ 0.3 m above |
| 5 | Acceptance per section (foam pig, calliper, air test) after backfill | **H** | operator annex forms | calliper passes, Δp ≤ spec |
| 6 | Trenchless transitions after pit backfill | H | test sheet | as 5 |
| 7 | MV trench/bedding before laying | H | checklist | depth, sand, radius |
| 8 | MV pulling force record | H | winch chart | F ≤ 0.8 F_perm |
| 9 | Joint pit dry/clean, joint record, survey before backfill | H | joint record | – |
| 10 | Sheath test (interim/final) | H | certificate | per VDE 0276-620/spec |
| 11 | VLF/TE/tan δ | H | certificate | per operator |
| 12 | CP pipe contact work test | H | test record | pull/bend test pass |
| 13 | Holiday test field joints (trenchless strings) before pull-in/jacking | **H** | holiday log | 0 holidays |
| 14 | IJ insulation test before station pressure test | H | record | ≥ spec MΩ |
| 15 | Current-injection test per section before permanent earthing | **H** | CP report | ru ≥ spec |
| 16 | Earth electrode resistance | W | measurement | ≤ design R |
| 17 | Decoupler installation and function | W | record | – |
| 18 | As-built GNSS of couplers, shafts, TPs, electrodes | W | point file | completeness |

## 4. Acceptance / handover
- [ ] Duct documentation per operator annexes (lengths, metre marks, couplers, test results, colours).
- [ ] Cable records (drum numbers, lengths, joints, tests).
- [ ] CP records: TP list with coordinates, contact records, IJ tests, injection-test reports, holiday logs, electrode logs and resistances.
- [ ] As-built drawings and GIS data.
- [ ] Residual material returned/declared (client-supplied).

## 5. LOD deliverable content
| LOD | Content |
|---|---|
| 300 | Regelquerschnitt with ducts/cables, clearances; drum & coupler plan; shaft list; trenchless duct solution per crossing; pull/blow calcs; test plan with values; TP list by type; screening per HV exposure; earthing concept draft; cost inputs; RFIs |
| 400 | Section pull/test plans; method statements (duct, MV, CP contacts, electrodes, HV work); ITP; construction-phase HV earthing concept; electrode design + permits; procurement specs (couplers, shafts, decouplers) |
| 500 | As-built survey of all CAB objects; test certificates; injection/holiday reports; earth measurements; NCR log |
| 700 | Handover dossier to operator, O&M notes (TP readings baseline, decoupler settings), warranty register |

## 6. Board output self-check (CAB files)
- [ ] `CAB_activity_engineering.json`: every activity with design_checks (standard + result + status), method_steps, crew_plant_notes with rate, hold_points, risks, open_points.
- [ ] `CAB_clash_inputs.json`: register clashes answered; new CL-161…179 with probability, impact, cost, time.
- [ ] `CAB_deliverables.json`: CAB-D-xxx with LOD, reviewer, hold point, due.
- [ ] `CAB_cost_inputs.json`: each finding with OZ, LV vs eng qty, € estimate, basis.
- [ ] `CAB_calcs.xlsx`: README + sheets; 0 formula errors after LibreOffice recalc.
- [ ] JSON validated (`python3 -c "import json;json.load(open(f))"`).
