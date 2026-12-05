# LV POSITION PLAYBOOK – Survey & quantity view (SUR)

For each family: **LT** = what to check in the long text · **Traps** · **Qty check** (formula/source) · **Method/crew** · **Cost drivers** · **Risks** · **RFI** (DE / EN pattern) · **Hits**. SUR owns quantity and measurement rule; price is EST, method is the owning discipline.

### F01 Survey items (Vermessung, Absteckung, Bestandsvermessung)
- LT: who provides control network, axis, strip, as-built; per weld or per km; format (operator CAD/GIS); accuracy class.
- Traps: survey "in EVP/BGK" (not itemised); client surveys welds but contractor must "provide access and wait"; drone/Urgelände missing.
- Qty: km route, points expected (METHODS WE-11), sheets.
- Method/crew: PRODUCTION_RATES §1–4. Cost: €30–60 k/km (DN 1000 gas, per-weld).
- Risks: waiting for client survey before backfill (hindrance), GIS format rework.
- RFI: „Bitte teilen Sie mit, ob die Bestandsvermessung je Schweißnaht durch den AG oder den AN erfolgt, und stellen Sie die Vermessungs- und CAD-Vorschrift des Netzbetreibers zur Verfügung.“ / "Please confirm whether as-built survey per weld is by the client or the contractor and provide the operator's survey and CAD specification."
- Hits: PIP, PLN, EST.

### F02 Main pipe-laying unit item (Einheitspreis Rohrverlegung, EVP, per m)
- LT: what is included (strip, trench, laying, backfill, reinstatement?); measured along axis between which points; through crossings/trenchless?
- Traps: EVP measured through separately paid trenchless/special sections (double count or deduction); grid vs ground length (WE-3).
- Qty: L_3D ground length of open-cut sections; list exclusions with chainage.
- Risks: deduction of trenchless lengths in final account (often 3–6 % of route).
- RFI: „Wird die Position … über die gesondert vergüteten grabenlosen Querungen und Sonderbereiche hinweg abgerechnet? Bitte Abrechnungsgrenzen (Stationierung) benennen.“ / "Is item … measured through the separately paid trenchless crossings and special sections? Please state the measurement limits (chainage)."
- Hits: XNG, EST, LAW.

### F03 Topsoil stripping and windrows (Oberbodenabtrag, Mieten)
- LT: m² or m³; strip width; separate yards/pits/access; subsoil separate?
- Traps: LV covers route strip only, not yards, pits, turning areas, haul-road widenings.
- Qty: A = width × L − exclusions + Σ temporary areas (survey/DTM); V = A × d (DIN 19639 plan).
- Method/crew: GEO/BBB. Cost: area and haul. Risks: ×10 under-measure on yards (PRODUCTION_RATES §6).
- RFI: „Sind Lagerplätze, Baugruben und Zufahrten in der Menge enthalten? Bitte Flächenplan beifügen.“ / "Are pipe yards, pits and accesses included in the quantity? Please provide an area plan."
- Hits: BBB, ENV, GEO.

### F04 Trench excavation per Homogenbereich / depth class (Grabenaushub)
- LT: HB definitions (DIN 18300) and their chainage; depth classes; theoretical RQ vs actual; working space; measured from original or stripped ground.
- Traps: HB thicknesses not mapped per chainage; depth class assignment of whole trench vs layer; slope angle not fixed.
- Qty: METHODS §2, WE-1; sensitivity slope 45°/60° (±26 %).
- Method/crew: GEO (excavator 80–250 m³/h). Risks: billing on actual slopes disputed.
- RFI: „Bitte bestätigen Sie den Abrechnungsquerschnitt (Sohlbreite, Böschungsneigung, Bezugshorizont) und die Zuordnung der Homogenbereiche je Station.“ / "Please confirm the measurement cross-section (bottom width, slope, reference level) and the Homogenbereich allocation per chainage."
- Hits: GEO, EST.

### F05 Soil exchange / peat replacement (Bodenaustausch)
- LT: m³ by profile, by joint levelling, or by delivery tickets; disposal separate?
- Traps: depth only known after excavation (hidden work); swell/compaction factors.
- Qty: L_peat × A_exchange from borehole peat base; conf C until probing.
- Risks: unsigned Aufmaß → lost revenue. Hold point: joint levelling before refill.
- RFI: „Abrechnung Bodenaustausch nach gemeinsamem Aufmaß (Nivellement vor Verfüllung)? Bitte Bestätigung.“ / "Soil exchange measured by joint survey (levelling before refill)? Please confirm."
- Hits: GEO, BBB, ENV (spoil).

### F06 Bedding and pipe zone (Bettung, Leitungszone)
- LT: material, thickness, m or m³, included in EVP?
- Qty: METHODS §2 (WE-1: 3.41 m²/m DN 1000). Traps: imported vs re-used soil; sand for crossings.
- Hits: GEO, PIP.

### F07 Shoring / sheet piles (Verbau, Spundwand)
- LT: m² wall (driven vs visible), t steel, per pit; extraction and Vorhaltung included?; profile.
- Traps: rule spread ×1.5–2.0 (WE-7); Vorhaltung days per m² missing.
- Qty: perimeter × length per pit/crossing from register; per-km deep sections from longitudinal section.
- Risks: over-measured LV → fixed cost recovery (WE-5). Hold point: driving log before extraction.
- RFI: „Abrechnung Spundwand: Rammfläche oder sichtbare Fläche? Vorhaltung je m² und Tag oder pauschal?“ / "Sheet-pile measurement: driven or visible area? Rental per m² and day or included?"
- Hits: GEO, XNG, EST.

### F08 Dewatering (Wasserhaltung: Brunnen, Spülfilter, Dränage, Betrieb, Aufbereitung)
- LT: units (St, well-m, lfm, d per plant, m³), plant sizes, standby days, discharge lines, permits.
- Traps: operation days counted per site vs per plant; LV days ≪ method duration (WE-12); well unit St vs m.
- Qty: section lengths × type from geotech + crossing density; days from schedule.
- Risks: largest systematic under-measure in German pipeline LVs. Evidence: weekly pump-hour and water-meter sheets.
- RFI: „Bitte Abrechnungseinheit der Brunnen (Stück oder Bohrmeter) und Zählweise der Betriebstage (je Anlage) bestätigen.“ / "Please confirm the unit for wells (each or drilled metre) and how operating days are counted (per plant)."
- Hits: GEO, ENV, PLN, EST.

### F09 Haul roads and special areas (Baustraßen, Lastverteilung, Sonderflächen)
- LT: m per type once per section, m² special areas, build/remove/Vorhaltung, re-use.
- Traps: road counted once though used twice; steel plates vs mats; widenings at pits.
- Qty: section lengths by type (BBB plan) + pit/yard areas.
- Hits: BBB, GEO, PLN.

### F10 Pipe stringing, bending, welding (free-issue pipe)
- LT: per m or per joint/weld; pipe handling from yard; tally duties.
- Qty: METHODS §4, WE-2 (L_issue, joints, welds, bends, t).
- Traps: bends counted per bend vs per joint; tie-in welds separate; surplus return.
- Hits: PIP, WELD, SCM.

### F11 Tie-ins, golden welds, tie-in pits (Einbindung, Einbindegruben)
- LT: St per tie-in; pit included?; number of test sections drives tie-ins.
- Qty: tie-ins = test sections − 1 + crossings pre-tested + stations + valve sites.
- Traps: LV counts fewer pits than test-section joints (typically 2–3 pits short).
- RFI: „Bitte Anzahl und Lage der Einbinde- und Abschnittsgruben bestätigen (Druckprüfabschnitte).“ / "Please confirm number and location of tie-in and section pits (test sections)."
- Hits: PIP, PLN.

### F12 Trenchless crossings (auger, ram, pilot, Direct Pipe, microtunnel, HDD)
- LT: m between PPA/PPE or shaft faces vs horizontal projection; per method; casing vs product pipe.
- Traps: split per method differs strongly from LV (±40–85 %) though total ±5 %.
- Qty: crossing register per crossing + method + length; HDD along path.
- RFI: „Abrechnungslänge grabenloser Querungen: zwischen Rohranfang/-ende oder zwischen Grubeninnenkanten? HDD: Bohrlänge oder Horizontalprojektion?“ / "Measurement length of trenchless crossings: product pipe start/end or pit inner faces? HDD: drilled length or horizontal projection?"
- Hits: TRL/XNG, EST.

### F13 Launch/reception pits (Start- und Zielgruben)
- LT: St per pit or per crossing; shoring and dewatering included?
- Traps: per crossing vs per pit (×2); ram pits unpaid.
- Qty: pits = drives × 2 (minus shared pits).
- Hits: XNG, GEO.

### F14 Open-cut crossings (roads, ditches, utilities)
- LT: St per crossing or m; traffic management separate; deepening.
- Qty: register count by type, deepening extra length and excavation.
- Hits: XNG, CAB.

### F15 Buoyancy control (Betonreiter, Anker, Ballast)
- LT: St per weight type; installation vs supply; erosion protection at watercourses.
- Qty: WE-10 count per buoyant length; list with chainage.
- Traps: LV count < 20 % of required. Hold point: count before backfill.
- Hits: GEO, PIP.

### F16 Drainage repairs (Dränagen, Vorflut)
- LT: m per DN, St per connection, cadastre provided?
- Traps: no drain cadastre → count by crossing density (drains/km from register) + RFI.
- Hits: BBB, ENV.

### F17 Cable/duct installation (Kabelschutzrohr, LWL-Mikrorohr)
- LT: m per route or per duct; handholes St; testing per section.
- Traps: 2 vs 3 ducts; tails at handholes; through trenchless crossings.
- Qty: L_route × n_ducts + tails (2–5 m per handhole).
- Hits: CAB.

### F18 Pressure test, drying, pigging (Druckprüfung)
- LT: m tested per section vs route; water supply/discharge items; test heads.
- Qty: WE-4 fill volume; sections from test plan.
- Hits: PIP, ENV.

### F19 Reinstatement and recultivation (Rekultivierung, Wiederherstellung)
- LT: m² per land use; deep loosening; seeding; road surfaces by layer.
- Qty: strip area actually used (survey) per land use; overtakes.
- Hits: BBB, XNG.

### F20 Fences, gates, tree protection, hedges (Zäune, Schutz)
- LT: m fence by type, St gates, temporary vs permanent; species fences (amphibian/beaver).
- Traps: protective fences required by permits but not itemised.
- Hits: ENV, HSE.

### F21 Pipe yards and site facilities (Rohrlagerplätze, BE-Flächen)
- LT: m² gravel per thickness, topsoil strip, fence, reinstatement.
- Qty: yard plan per site; DTM before/after.
- Hits: BBB, SCM, PLN.

### F22 Time-related items (Vorhaltung, Betrieb, Verkehrssicherung je Tag/Woche/Monat)
- LT: unit per day/week; per unit or per site; start/stop definition.
- Qty: schedule durations × units; compare LV.
- RFI: „Bitte Beginn und Ende der Vorhaltezeit definieren (Aufbau bis Rückbau oder Nutzungszeit).“ / "Please define start and end of the rental period (installation to removal or period of use)."
- Hits: PLN, EST.

### F23 Bedarfs-/Wahl-/Zulagepositionen (contingent, alternative, add-on items)
- LT: excluded from total? Zulage on which base item and quantity?
- Traps: Zulage depth (e.g. cover ≥ 1.20 m) measured from what level; contingent items later used as main items.
- Qty: engineering expectation with confidence; for Zulage compute the base length satisfying the condition from the chainage model.
- Hits: EST, LAW.

### F24 Daywork and archaeology/UXO support (Stundenlohn, Baggergestellung)
- LT: rates per hour per machine/person; reporting duty (§15 VOB/B); hours expected.
- Qty: archaeology km × h/km; UXO probing; from permits and ENV/HSE.
- Traps: unsigned daily lists → unpaid.
- Hits: ENV, HSE, EST.
