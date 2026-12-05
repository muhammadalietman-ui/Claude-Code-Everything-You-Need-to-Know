# LV_POSITION_PLAYBOOK – pipeline LV position families (PIP)

How to use: for every LV position in PIP scope, find its family below and work through the block. Record the result per OZ in `PIP_activity_engineering.json` / `PIP_cost_inputs.json`.
Each record needs: method, crew and rate (PRODUCTION_RATES), quantity check, cost drivers, risk, RFI if needed, interfaces.
RFIs are internal proposals with status HOLD. Word them neutrally: no prices, no admissions. Write them in DE and EN.
Discipline codes: GEO geotech · BBB soil · XNG crossings · TRL trenchless · CAB cables/CP · HSE · ENV · SUR survey · PLN planning · EST estimating · PRC procurement · WLD welding/NDT specialist.

---

### F01 Base item per metre (Einheitspreis Verlegung, "EVP" / Grundposition Rohrleitungsbau)
- **Check the long text:** which activities are bundled? Typical bundle: takeover, haulage, stringing, bending, welding, NDT, FJC, lowering, tie-ins, test, drying, documentation. Bundling can also put civil works into a separate base item. Supplements (Zulagen) for peat, extra depth or crossings.
- **Traps:**
  - FJC, golden welds, bends, weights or electrolytic tests are "included" but not quantified.
  - Measurement "along the axis" excludes pups and cut-outs.
  - Separate items with qty 1 (placeholders) hide the real volume.
- **Quantity check:** route length from the sheets vs. the LV metres. Crossing lengths: are they deducted or doubled (trenchless items + supplement)?
- **Method / rate:** decompose into F02–F16, build crew-days, then convert to €/m. Cross-check MH/m (2.5–4.0 MH/m wet DN 1000).
- **Cost drivers:** front length per release, tie-in count, lowering crew size, repair rate, drying.
- **Risk:** under-pricing by a factor of ≈ 2 when the decomposition is skipped.
- **RFI pattern:**
  - DE: „Bitte bestätigen Sie, welche Teilleistungen (u. a. Nachumhüllung, Garantienähte, Kaltbögen, Betonreiter, Trocknung) in Pos. <OZ> enthalten sind und welche gesondert vergütet werden."
  - EN: "Please confirm which partial services (incl. field-joint coating, golden welds, cold bends, concrete weights, drying) are included in item <OZ> and which are paid separately."
- **Hits:** EST, PLN, SUR.

### F02 Pipe takeover from the client, pipe yards (Rohrübernahme, Rohrlagerplatz)
- **Check:** free issue or contractor supply; takeover point (mill, port, yard); who unloads; inspection scope (certificates 3.1/3.2, bevel, coating damage, ovality); yard rules (layers, berms); who builds and restores the yard.
- **Traps:**
  - Yard topsoil and gravel areas far too small (lesson: actual stripped area ≈ 15 × the LV quantity).
  - Demurrage and rehandling not covered.
  - Damaged-pipe procedure missing.
- **Quantity check:** yard area by M10. Rehandling count (yard → strip, strip → bending → strip).
- **Crew/rate:** yard crew, 60–120 joints/d DN 1000.
- **Risk:** delivery gaps (just-in-time); coating damage claims.
- **RFI:**
  - DE: „Bitte teilen Sie die vorgesehenen Rohrlagerplätze, deren Herrichtungsumfang (Oberbodenabtrag, Schotter, Rückbau) und das Übernahmeprotokoll (Prüfumfang, Schadensregelung) mit."
  - EN: "Please provide the planned pipe yards, their preparation scope (topsoil strip, gravel, removal) and the takeover protocol (inspection scope, damage procedure)."
- **Hits:** BBB, ENV, PRC, SUR.

### F03 Haulage and stringing (Rohrtransport, Ausfahren/Ausstrecken)
- **Check:** haul distances; road permits for 18 m loads; strip access points; tracked carriers required by soil protection; stringing time windows.
- **Traps:**
  - Strip too narrow for stringing beside spoil.
  - No stringing allowed in breeding areas.
  - Haul roads priced by GEO/BBB but not ready ahead of stringing.
- **Quantity check:** joints = length/joint length × 1.01 (pups, cut-outs).
- **Crew/rate:** 60–120 joints/d (DN 1000); trucks 12–20 joints/d each.
- **Cost drivers:** distance, tracked carriers, double handling.
- **RFI:**
  - DE: „Bitte bestätigen Sie die zulässigen Zufahrten zum Arbeitsstreifen sowie Einschränkungen für das Ausfahren der Rohre (Zeitfenster, Tabuflächen)."
  - EN: "Please confirm the permitted access points to the working strip and restrictions for pipe stringing (time windows, no-go areas)."
- **Hits:** BBB, ENV, PLN.

### F04 Bends: cold field bends, factory bends, mitres (Kaltbögen, Induktivbögen, Segmentbögen)
- **Check:**
  - bend limits (degrees per D, R_min, ovality, tangents);
  - who supplies factory bends;
  - MTO of bends (often missing);
  - coating of bends (PU), wall-thickness changes;
  - for water DN ≥ 1600: mitre design, internal lining repair, external coating of the bend pipe.
- **Traps:**
  - No bend list in the tender.
  - Bending done on the yard (rehandling).
  - Mitre coating has no LV item (lesson: several thousand m² of bend-pipe coating missing on a DN 2200 lot).
- **Quantity check:** take off bends from the longitudinal sections (M2): sags × 4, pits × 2, PIs × 1–2. Benchmark 20–35 % of joints in crossing-rich flat land.
- **Crew/rate:** 6–12 bends/d DN 1000.
- **Risk:** bends missing at the front → line-up stops; ovality fails gauge.
- **RFI:**
  - DE: „Bitte stellen Sie eine Bogenliste (Lage, Winkel, Radius, Bauart) zur Verfügung und bestätigen Sie die zulässigen Grenzwerte für Kaltbögen (Winkel je Rohrdurchmesser, Ovalität, Mindestgeradlänge)."
  - EN: "Please provide a bend list (location, angle, radius, type) and confirm the permissible limits for cold field bends (angle per pipe diameter, ovality, minimum tangent length)."
- **Hits:** SUR, PRC, WLD.

### F05 Line-up and welding, NDT (Vorstrecken und Schweißen, ZfP) – reference only
- PIP checks only the interfaces:
  - weld count from the joint count + tie-ins + bends + pups;
  - the welding front vs. lowering/backfill (open-trench limits);
  - weather protection;
  - who pays repairs and re-shots.
- All technical content (WPS/WPQR, H2 requirements, NDT scope, acceptance, repair rates, crews) → **`de-welding-ndt-specialist`**. Take their crew/rate and repair rate into the spread balance.
- **Hits:** WLD, PLN, EST, HSE (radiography).

### F06 Field-joint coating, coating repair, blasting (Nachumhüllung, Umhüllungsausbesserung, Strahlentrostung)
- **Check:**
  - system (3-layer shrink sleeve, tape, liquid PU, GRP);
  - client product list;
  - PQT/APT (procedure test);
  - holiday-test voltage;
  - personnel qualification GW 15;
  - repair items PE/PU (m²);
  - blast area items.
- **Traps:**
  - FJC hidden in the base item while the m² items cover only repairs.
  - Fittings coated with PU (different system).
  - Climate rules → tent and heating costs.
- **Quantity check:** sleeves = welds incl. tie-ins and repairs re-coated. m² by M8.
- **Crew/rate:** 12–20 sleeves/d per unit.
- **Cost drivers:** supply + apply subcontract vs. own crew; induction heating; weather.
- **RFI:**
  - DE: „Bitte bestätigen Sie das zugelassene Nachumhüllungssystem (Produktliste), die Prüfspannung der Porenprüfung und ob die Nachumhüllung der Rundnähte in Pos. <OZ> enthalten ist."
  - EN: "Please confirm the approved field-joint coating system (product list), the holiday-test voltage and whether coating of girth welds is included in item <OZ>."
- **Hits:** WLD, CAB, PRC.

### F07 GRP armour and electrolytic holiday test for trenchless pipes (GFK-Ummantelung, elektrolytische Prüfung)
- **Check:** GRP thickness, cure time, which firm tests (client-approved), booking rules, per-weld or per-string price.
- **Traps:**
  - Test call-out and waiting costs.
  - Test before push is a hold point on the trenchless critical path.
- **Quantity check:** welds in trenchless strings (each drive: joints + 1).
- **Rate:** 4–8 joints/d. Test booking ≥ 48 h ahead.
- **RFI:**
  - DE: „Bitte benennen Sie die für die elektrolytische Prüfung zugelassenen Prüfstellen und die Vorlaufzeit für die Beauftragung."
  - EN: "Please name the approved inspection bodies for the electrolytic holiday test and the lead time for booking."
- **Hits:** TRL, XNG, PRC, PLN.

### F08 Lowering-in (Absenken / Einheben)
- **Check:**
  - lowering method (moving lowering vs. single joints);
  - lift-plan requirements;
  - ground-pressure limits for sidebooms (exemptions?);
  - holiday test before lowering;
  - padding/bedding before lowering;
  - open-trench limits;
  - lowering only into a dewatered trench.
- **Traps:**
  - Too few sidebooms priced (M3).
  - Mats and steel plates for the lowering lane not priced.
  - Weld-on-skids-then-trench sequence vs. trench-first in high groundwater.
- **Quantity check:** metres per section; number of strings.
- **Crew/rate:** 300–800 m/d DN 1000 (≈ 400 m/d wet); 6–8 sidebooms.
- **Risk:** pipe floats; coating damage; soil-protection stop.
- **RFI:**
  - DE: „Bitte bestätigen Sie, ob für Seitenbäume beim Absenken eine Ausnahme vom zulässigen Kontaktflächendruck gilt bzw. welche lastverteilenden Maßnahmen gefordert sind."
  - EN: "Please confirm whether sidebooms are exempt from the permitted ground contact pressure during lowering-in, or which load-spreading measures are required."
- **Hits:** GEO, BBB, HSE, SUR.

### F09 Buoyancy control (Betonreiter, Ballastierung, Schraubanker, Betonummantelung)
- **Check:** weight type and drawing (client standard), spacing rule, cover credit, delivery (client or contractor), pads/rock-shield, anchors allowed?
- **Traps:**
  - LV quantity far below soil-report lengths × spacing (lesson: 2–5 × low).
  - Weights needed in the construction stage even where the operating stage is OK.
- **Quantity check:** M4 per soil zone (water/peat density), compared with the LV. Cost the difference as a quantity risk (VOB/B §2(3)).
- **Crew/rate:** 40–80 weights/d.
- **RFI:**
  - DE: „Die Anzahl der Betonreiter in Pos. <OZ> weicht erheblich von der aus dem Baugrundgutachten ableitbaren Menge ab. Bitte bestätigen Sie die Bemessungsgrundlage (Abstand, Wichte, Sicherheitsbeiwert, Ansatz der Überdeckung) und die Menge."
  - EN: "The number of concrete weights in item <OZ> differs significantly from the quantity derived from the soil report. Please confirm the design basis (spacing, unit weight, safety factor, cover credit) and the quantity."
- **Hits:** GEO (owner of the soil data), PRC, EST, SUR.

### F10 Tie-ins and tie-in pits (Einbindungen, Verbindungen, Kopflöcher / Einbindegruben)
- **Check:** how many pits are paid; pit geometry (DIN 4124 working space); shoring and dewatering of pits; who decides the tie-in positions.
- **Traps:** only a few pits in the LV against 20–30 tie-ins per 5 km; wet pits halve the output.
- **Quantity check:** M5 count.
- **Crew/rate:** 1.3–2 tie-ins/d per crew.
- **RFI:**
  - DE: „Bitte bestätigen Sie, ob Kopflöcher für Verbindungsnähte mit der Grundposition abgegolten sind oder über Pos. <OZ> abgerechnet werden."
  - EN: "Please confirm whether head holes for tie-in welds are covered by the base item or measured under item <OZ>."
- **Hits:** GEO, WLD, HSE, PLN.

### F11 Golden welds / section connections (Garantienähte, Abschnittsverbindungen)
- **Check:** count (M5); expert/client release procedure; NDT scope; who connects to adjacent lots or existing lines; gas-free / purge requirements at live tie-ins (operator).
- **Traps:**
  - Lot boundary connections unassigned.
  - Station tie-ins counted twice or not at all.
- **Rate:** 2–3 crew-days each, plus waiting for the expert.
- **RFI:**
  - DE: „Bitte bestätigen Sie, wer die Verbindung an den Losgrenzen bzw. an bestehende Leitungen herstellt und welche Prüfanforderungen für Garantienähte gelten."
  - EN: "Please confirm who makes the connections at the lot boundaries and to existing pipelines, and which test requirements apply to golden welds."
- **Hits:** WLD, PLN, LAW (interface risk).

### F12 Cut-outs, pipe cuts, replacement welds, additional welds (St-items, DN ranges)
- **Check:** these are unit items for variations and repairs (qty 1 placeholders). Unit price must cover mobilisation of a crew + NDT + FJC.
- **Traps:**
  - Placeholder quantities invite speculative pricing. Price them realistically: they will be used for client changes.
  - Small DN items need a different welder qualification.
- **Method:** price as a crew-hour build-up (≈ 0.5–1.5 crew-days each, DN-dependent).
- **Hits:** EST, WLD, LAW.

### F13 Pressure test (Füllen, Abdrücken / Stresstest, Entleeren)
- **Check:**
  - test method (G 469 procedure, stress test);
  - test sections (who fixes them);
  - water source and discharge permits (who applies);
  - water quality;
  - expert witness;
  - pre-tests of trenchless strings;
  - trench backfilled before the test?
- **Traps:**
  - Sections in the LV differ from the schedule.
  - Water available only at a few points.
  - Iron-rich water → treatment.
  - Test of station piping separate (A2/B2).
- **Quantity check:** volumes per section (M6); elevation check; water re-use plan.
- **Rate:** 8–15 WD per section.
- **RFI:**
  - DE: „Bitte bestätigen Sie die vorgesehenen Prüfabschnitte, die Entnahme- und Einleitstellen für das Prüfwasser einschließlich Erlaubnissen sowie das anzuwendende Prüfverfahren nach DVGW G 469."
  - EN: "Please confirm the planned test sections, the abstraction and discharge points for test water incl. permits, and the applicable test procedure per DVGW G 469."
- **Hits:** ENV (WHG), GEO (discharge lines), PLN, CAB (current injection).

### F14 Dewatering by pigging and drying (Entleeren durch Molchen, Lufttrocknung, Vakuumtrocknung)
- **Check:** dew-point acceptance and measuring point; nitrogen/dry-air fill after drying; who provides the pig traps.
- **Traps:**
  - Drying scheduled at the end for the whole lot (completion risk).
  - Dew-point "assistance" items without a duration.
- **Quantity check:** M7 duration per section; sets needed to meet the end date.
- **RFI:**
  - DE: „Bitte bestätigen Sie den geforderten Taupunkt (Messort, Druckbezug, Haltezeit) als Abnahmekriterium der Trocknung."
  - EN: "Please confirm the required dew point (measuring location, pressure reference, hold time) as the acceptance criterion for drying."
- **Hits:** PLN, HSE (compressed air), ENV (noise at night).

### F15 Gauge plate and calliper pigging (Kaliberplatte, Messmolchung mechanisch/elektronisch)
- **Check:** plate diameter; calliper type (multi-channel), witness, report time, dent limits, dig-up obligation and payment.
- **Traps:** a repeat run after repairs is not paid; launcher/receiver not in the LV.
- **RFI:**
  - DE: „Bitte bestätigen Sie den Durchmesser der Kaliberplatte, die Grenzwerte für Beulen sowie die Vergütung von Freilegungen und Wiederholungsmolchungen."
  - EN: "Please confirm the gauge-plate diameter, the dent acceptance limits and the payment for excavations and repeat pig runs."
- **Hits:** SUR, EST.

### F16 Station piping and station tests (Stationsverrohrung, Druckprüfung A2/B2)
- **Check:** isometrics and material lists (often missing); free-issue valves; small-bore welds; separate tests; painting.
- **Traps:** a lump sum without drawings; valve delivery late → golden welds late.
- **RFI:**
  - DE: „Bitte stellen Sie Isometrien und Materiallisten der Stationen sowie die Beistellung der Armaturen (Termine) zur Verfügung."
  - EN: "Please provide station isometrics and material lists and the free-issue valve delivery dates."
- **Hits:** WLD, PRC, CAB (isolating joints, earthing).

### F17 CP connections and test points (KKS-Messstellen, Kabelanschlüsse)
- **Check:** connection method (pin brazing/stud welding per client rule), cables, posts (civil or PIP), coordination with the CP subcontractor.
- PIP provides positions and connections. **CAB** owns the design and AC mitigation.
- **Hits:** CAB, SUR.

### F18 Assistance items (Mithilfe Begasung, Taupunktmessung, Funktionsprüfung Armaturen)
- **Check:** lump-sum items. Define crew, days and standby in the assumptions; risk of long waits for the operator.
- **RFI:**
  - DE: „Bitte geben Sie den erwarteten Umfang (Personal, Dauer) der Mithilfeleistungen bei Begasung und Funktionsprüfungen an."
  - EN: "Please state the expected scope (personnel, duration) of assistance during gas filling and function tests."
- **Hits:** PLN, EST.

### F19 Daywork crew rates (Einheitspreise Kolonnen: Ausfahren, Schweißen, Absenken, Verbinden, Druckprüfung, Trocknung, Molchung)
- **Check:** crew composition defined by the client? Per hour or per day? Plant included?
- Price from the same crew build-up as the main items (consistency checked by the client).
- **Hits:** EST, LAW.

### F20 Water mains: flushing, disinfection, hygiene (Spülen, Desinfektion W 291)
- **Check:** flushing method, chlorine dosing and neutralisation before discharge, sampling and lab, repeat if samples fail, internal lining repair at welds (confined space).
- **Traps:** neutralisation chemicals and discharge permits; internal FJC for DN ≥ 800.
- **Hits:** ENV, HSE (confined space), WLD.

### F21 As-built and pipe book (Rohrbuch, Bestandsdokumentation)
- **Check:** data model (weld no. as key), coordinates per weld before backfill, cover measurement, formats (GIS, PDF, XML), deadlines.
- **Traps:** client surveys every weld in an open trench → output limit (DN 2200 lesson: survey response > 0.8 d breaks a 200 m open-trench limit).
- **Hits:** SUR, WLD, CAB.

### F22 Trenchless product strings (crossing pipes, HDD/DP strings, pre-tests)
- PIP owns: string fabrication on rollers, FJC + GRP, pre-test, ballast water planning input, tie-ins to the mainline.
- **`de-trenchless-engineer`** owns pull/thrust forces and the drive.
- **Check:** pre-test pressure and duration; string laydown area; roller spacing.
- **Hits:** TRL, XNG, GEO, PLN.
