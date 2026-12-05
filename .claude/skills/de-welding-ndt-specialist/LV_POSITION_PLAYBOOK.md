# LV POSITION PLAYBOOK – Welding & NDT

For every LV position family: **Check** (long text) · **Traps** · **Quantity check** · **Method / crew / rate** · **Cost drivers** · **Risks** · **RFI pattern (DE / EN)** · **Hits**. In German gas and water LVs welding is often included in "Rohr verlegen" (EVP) – then the welding scope must still be engineered and priced inside that unit rate.

## 1. Verfahrensprüfungen (WPQR) / welding procedure qualification
- Check: who supplies coupons (free-issue pipe?), number of WPQRs paid separately or in EVP, Sachverständiger witness, H2 tests (hardness, toughness, CTOD/KIH).
- Traps: one WPQR assumed for all walls/grades; repair WPQR forgotten; H2 tests not described but "H2-ready" in the title.
- Qty: count WPS by process × wall group × application (`SKILL.md` step 3); typical 5–8 WPS per lot.
- Method/rate: 6–10 weeks per WPQR cycle; 15–40 kEUR each incl. lab [ANNAHME].
- Risks: failure → 4–6 weeks delay; late H2 requirements.
- RFI: „Bitte bestätigen Sie, ob für die Verfahrensprüfungen Prüfrohre (Abschnitte der beigestellten Leitungsrohre je Wanddicke) bereitgestellt werden und welche zusätzlichen Prüfungen für die H2-Tauglichkeit (Härte, Zähigkeit, bruchmechanische Kennwerte) gefordert sind.“ / "Please confirm whether test pipes (sections of free-issue line pipe per wall thickness) are provided for procedure qualification and which additional tests for hydrogen suitability (hardness, toughness, fracture-mechanics properties) are required."
- Hits: PIP lead, PRC (lab), PLN (lead time), LAW (spec gaps).

## 2. Schweißerprüfungen / welder and operator qualification
- Check: project-specific welder test required? Who pays failed tests? Foreign certificates accepted?
- Traps: API/ASME cards not accepted; downhill vs uphill position ranges; ISO 14732 operators for mechanised.
- Qty: welders to test = need × 1.15 / (1 − failure 0.1–0.25).
- Rate: 1 test-day per welder + 1–2 weeks results; 600–1,500 EUR per test incl. NDT/bend [ANNAHME].
- RFI: „Sind projektbezogene Schweißerprüfungen auf Projektrohr gefordert, und werden Schweißerprüfungen nach DIN EN ISO 9606-1 mit gültiger Bestätigung ohne Wiederholung anerkannt?“ / "Are project-specific welder tests on project pipe required, and are valid DIN EN ISO 9606-1 certificates with current confirmation accepted without re-testing?"
- Hits: PRC (labour), HSE (inductions).

## 3. Rundnähte Strecke mechanisiert / mainline girth welds, mechanised
- Check: process restrictions, bevel by contractor (facing on site?), AUT allowed, acceptance criteria, weather rules.
- Traps: EVP includes welding but schedule gives no released length for a firing line; clamp per DN not available; bevel of free-issue pipe unsuitable for narrow gap (re-bevel all).
- Qty: N_main × mechanised share (`METHODS.md` §1).
- Method/rate: `METHODS.md` §3; 40–80 welds/d peak DN 1000; plan in campaigns.
- Cost drivers: mobilisation of system (fixed 150–400 kEUR per campaign set incl. clamps/bugs/shacks [ANNAHME]), operator wages, gas/wire, shelters.
- Risks: LoF under RT; long welded strings beside a closed strip; low utilisation.
- RFI: „Ist der Einsatz mechanisierter MSG-Schweißverfahren mit Engspaltfuge und automatisierter Ultraschallprüfung (AUT/PAUT) anstelle der Durchstrahlungsprüfung zulässig?“ / "Is the use of mechanised GMAW with narrow-gap bevel and automated ultrasonic testing (AUT/PAUT) instead of radiography permitted?"
- Hits: PLN, GEO (open trench), SOIL (haul road).

## 4. Rundnähte manuell / manual girth welds (bends, crossings, short strings)
- Check: cellulosic allowed? preheat; uphill/downhill.
- Traps: manual share underestimated (fragmented routes 30–40 %); bends welded "in line" not counted.
- Rate: 15–30 welds/d per manual line DN 1000.
- RFI only where spec unclear (electrode type, H2).
- Hits: XNG (crossing strings), PIP (bends).

## 5. Einbindungen / tie-ins (Einbindenaht, Kopfloch)
- Check: number of tie-in pits in LV vs needed (string breaks), pit size, shoring, dewatering, whether NDT is in the pit position.
- Traps: LV gives 1–2 pits per section; reality 1 per 100–250 m in fragmented routes; wet pits.
- Qty: count breaks from route: crossings × 2, archaeology/environment gaps × 2, section ends, valve stations.
- Method/rate: `METHODS.md` §6; 1.2–2.5 welds/d per crew.
- Risks: cold cracking (moisture, stress from lifting strings), pits flooded.
- RFI: „Die Anzahl der Einbindegruben im LV entspricht nicht der Anzahl der aus Kreuzungen und Bauzeitenfenstern resultierenden Einbindungen. Bitte bestätigen Sie die Abrechnung zusätzlicher Einbindegruben nach Einheitspreis.“ / "The number of tie-in pits in the BoQ does not match the tie-ins resulting from crossings and construction windows. Please confirm that additional tie-in pits are paid at the unit rate."
- Hits: GEO, HSE, PLN.

## 6. Golden Welds / Schlussnähte ohne Druckprüfung
- Check: count, NDT required (RT + UT/PAUT + MT), Sachverständiger release, measured pups, low-H WPS.
- Traps: LV has only lot connections; DPA section joints and station tie-ins missing.
- Rate: 1 per 1.5–3 crew-days + delayed NDT 24–48 h.
- RFI: „Bitte bestätigen Sie Anzahl, Prüfumfang und Freigabeverfahren der nicht druckgeprüften Schlussnähte (Golden Welds).“ / "Please confirm number, NDT extent and release procedure for non-pressure-tested closure welds (golden welds)."
- Hits: PIP (test sections), GEO (pits), SUR.

## 7. Passstücke / pups, Wanddickenübergänge / wall transitions
- Check: taper 1:4 or transition pup; pipe of next wall available; pup min length (≥ 1 D or ≥ 1 m [ANNAHME spec]).
- Traps: transition WPS not qualified; repair rate 2–3×.
- Qty: 2 per crossing with heavier wall, + per station.
- Hits: XNG, PIP.

## 8. Bögen anschweißen / factory and induction bends, fittings
- Check: bend wall/grade differs (heavier wall, different CE → preheat), PU-coated fittings, bevel prep.
- Traps: different material group outside WPQR range.
- Hits: PIP, PRC (bend supply).

## 9. Reparaturen und Ausschnitte / repairs and cut-outs
- Check: who pays repairs and re-NDT (normally contractor); max repairs per location; crack rule.
- Traps: priced at 2–3 % when evidence shows 7–8 %; cut-outs need extra tie-in and pipe.
- Qty: `METHODS.md` §8.
- RFI usually none; price risk. If spec unclear: „Bitte bestätigen Sie die zulässige Anzahl von Reparaturen je Nahtstelle und die maximale Reparaturlänge.“ / "Please confirm the permitted number of repairs per location and the maximum repair length."
- Hits: EST, PLN.

## 10. ZfP Durchstrahlung / RT
- Check: extent (100 %?), class B, acceptance level, film vs digital, archive period, who provides the NDT (contractor vs client's third party).
- Traps: per-weld price only – standby not covered; radiation permits; night work near roads.
- Rate: crawler 25–50/d; DWSI 6–12/d.
- RFI: „Ist die ZfP vom Auftragnehmer zu erbringen oder wird sie durch einen vom Auftraggeber beauftragten Prüfer durchgeführt? Wer trägt Warte- und Bereitschaftszeiten?“ / "Is NDT provided by the contractor or by an inspector appointed by the client? Who bears waiting and standby time?"
- Hits: HSE (StrlSchG zones), PRC (NU), EST.

## 11. ZfP Ultraschall / UT, PAUT, AUT, TOFD
- Check: allowed as alternative or in addition; ECA acceptance; system qualification (blocks per bevel).
- Traps: AUT calibration blocks need the final WPS bevel – long lead 2–4 weeks; ECA requires CTOD testing.
- Hits: PIP lead (no-hydrotest), LAW (spec).

## 12. MT/PT, VT, hardness checks on site
- Check: MT on golden welds/repairs/branches; field hardness (portable UCI/Leeb) for H2 [ANNAHME spec].
- Hits: QA.

## 13. Wetterschutz, Vorwärmen / weather protection, preheat
- Check: separate position or in EVP? Winter work forced by species windows.
- Traps: not priced; shacks/tents per station; induction units.
- Cost: shelter + induction per crew 2–6 kEUR/month [ANNAHME]; winter factor `PRODUCTION_RATES.md` §5.
- Hits: ENV, PLN, SOIL.

## 14. Abzweige, Stutzen, Anbohrungen, Schweißen an in Betrieb befindlichen Leitungen
- Check: in-service welding per EN 12732 (burn-through, cooling rate in flowing gas), sleeve/branch WPS, hot-tap procedure, operator presence.
- Traps: in-service WPS needs separate qualification with simulated flow; hardness higher.
- RFI: „Bitte bestätigen Sie, ob Schweißarbeiten an in Betrieb befindlichen Leitungen durch den Auftragnehmer oder den Netzbetreiber ausgeführt werden.“ / "Please confirm whether welding on in-service pipelines is performed by the contractor or the network operator."
- Hits: HSE, PIP, LAW.

## 15. KKS-Anschlüsse / CP connections (pin brazing, stud welding)
- Check: method (Stiftlöten/Bolzenschweißen), work test, not on girth weld (distance ≥ 100–150 mm [ANNAHME]), hardness for H2.
- Hits: CAB (CP cables).

## 16. Schweißdokumentation, Rohrbuch, Schweißnahtplan / weld documentation
- Check: data format (client database, Excel), weld coordinates, film archive, digital RT, deadlines (daily/weekly), as-built.
- Traps: documentation crew not priced (1 doc controller per 1,500–2,500 welds), late dossier blocks acceptance.
- Hits: SUR (weld coordinates), PIP lead (Rohrbuch).

## Common RFI rules
Neutral wording, no price hints, DE + EN, on HOLD for internal release. One question per RFI; quote OZ only in private files.
