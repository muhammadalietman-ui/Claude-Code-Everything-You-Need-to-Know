# LV_POSITION_PLAYBOOK – legal reading of LV and contract position families (LAW)

The lawyer does not price crews – the lawyer decides **who carries which risk under the wording**, whether the wording is valid, what must be asked, and what the estimator must add. For each family: *What to check · Traps · Quantity/plausibility check · Legal treatment · Pricing input to EST · Risks · RFI pattern (DE/EN) · Disciplines hit.* Use with `METHODS.md` §2 (clause matrix) and §4 (drafting pattern).

General rule for every LV: read **preamble (Vorbemerkungen) + section headers + long text + ATV (VOB/C) Abschnitt 4 (Nebenleistung vs Besondere Leistung) + Abschnitt 5 (measurement)** together. A "Besondere Leistung" not in the LV is paid extra (§ 2(6) VOB/B) unless the preamble validly includes it.

---

### 1. Vorbemerkungen / preamble and general clauses
- **Check**: catch-all sentences ("alle Erschwernisse", "sämtliche Nebenleistungen", "Baugrundrisiko", "keine Zusatzvergütung", "gemäß Antragsunterlagen"), references to documents not supplied, order of precedence, measurement rules (REB/VOB/C vs own).
- **Traps**: risk transfers hidden in technical preambles; "AN hat sich vor Angebotsabgabe über alle Verhältnisse zu informieren" (site-inspection clause) used to shift ground risk.
- **Quantity check**: none – but list every cross-reference.
- **Legal treatment**: AGB; § 305c surprising? § 307(2) deviation from § 645 BGB / DIN 18299 Abschn. 0? → clause matrix rows; ambiguity → contractor-friendly reading recorded.
- **Pricing input**: residual EV with enforce_factor 0.25–0.5.
- **RFI**: DE "Die Vorbemerkung [Nr.] bestimmt, dass [Inhalt]. Bitte bestätigen Sie, dass hiervon nur Verhältnisse erfasst sind, die in den Vergabeunterlagen beschrieben sind." / EN "Preamble [no.] states [content]. Please confirm that it covers only conditions described in the tender documents."
- **Disciplines**: all.

### 2. Baustelleneinrichtung / site set-up (lump sum, often split payment)
- **Check**: payment split (e.g. 50/50 set-up/removal), what is included (yards, pipe yard, haul roads, offices, fencing), duration basis, extension mechanism if time extended.
- **Traps**: time-related costs (Vorhaltung) only in a lump sum without per-week price → EoT unpaid unless claimed under § 2(5)/§ 6(6)/§ 642.
- **Legal treatment**: ask for time-related item or per-week rate; preserve § 6 rights.
- **Pricing input**: escalation on set-up; extension risk.
- **RFI**: DE "Bitte teilen Sie mit, nach welcher Position die zeitabhängigen Kosten der Baustelleneinrichtung bei einer vom AG veranlassten Bauzeitverlängerung vergütet werden." / EN "Please state under which item time-related site set-up costs are paid in case of a client-caused extension of time."
- **Disciplines**: EST, PLN.

### 3. Bedarfspositionen (Eventualpositionen) and Wahlpositionen
- **Check**: marked "nur auf Anordnung"/"Bedarf"/"Wahl"; included in total or not; quantity "1"; prices binding for any quantity?
- **Traps**: unit price for quantity 1 later applied to large quantities (no § 2(3) if contract excludes it) → speculative pricing risk both ways; Wahlposition decided after award changes method.
- **Legal treatment**: § 2(3) applies unless excluded; check exclusion clause validity; Bedarfspositionen in public procurement only exceptionally – note for Rüge if overused.
- **Pricing input**: price at realistic quantity-independent cost (fixed + variable split visible in Urkalkulation).
- **RFI**: DE "Bitte geben Sie für die Bedarfspositionen [OZ] die voraussichtlichen Mengen an bzw. bestätigen Sie, dass § 2 Abs. 3 VOB/B auf diese Positionen Anwendung findet." / EN "Please state the expected quantities for contingency items [OZ] or confirm that § 2(3) VOB/B applies to them."
- **Disciplines**: EST, SUR.

### 4. Stillstand / standby / crew-day positions
- **Check**: crew definition (who defines it – often bidder), included days ("bis zu X Werktage enthalten"), per event vs in total, per crew vs per spread, confirmation procedure ("sachlich richtig"), weekends, AVB standby % (e.g. 80 % of plant rates, 8 h).
- **Traps**: included days counted per crew and per event → large unpaid exposure; standby rate treated as exclusive compensation (excludes § 642/§ 6(6) for productivity loss).
- **Legal treatment**: ambiguity → § 305c(2); ask; define crews in calculation note (METHODS 4.2 f).
- **Pricing input**: included days × number of expected events × daily crew cost; full crew cost in standby rate (labour + plant + time-related BGK share).
- **RFI**: DE "Sind die in Pos. [OZ] enthaltenen [4] Werktage Stillstand je Ereignis, je Kolonne oder einmalig für die gesamte Vertragslaufzeit anzusetzen?" / EN "Are the [4] working days of standby included in item [OZ] per event, per crew or once for the entire contract?"
- **Disciplines**: EST, PLN, ENV, HSE.

### 5. Ground / earthworks (Homogenbereiche, Bodenklassen, Bodenaustausch, peat)
- **Check**: Homogenbereiche per DIN 18300 with parameters; soil report part of contract?; peat thickness/extent; obstacles; "alle Bodenarten"; replacement quantities.
- **Traps**: soil report "for information only"; Homogenbereich ranges so wide any soil fits; replacement only "nach Anordnung" with small quantities.
- **Legal treatment**: Baugrund = client material (§ 645 BGB); DIN 18299 Abschn. 0 description duty; leading cases "Wasserhaltung I/II" [verify] – bidder may rely on described conditions; deviations → § 2(5)/(6). Clauses shifting full ground risk in AGB → likely void (enforce 0.25–0.5).
- **Pricing input**: residual; quantity exposure on replacement/peat items (§ 2(3)).
- **RFI**: DE "Ist das Baugrundgutachten [Datum] Vertragsbestandteil? Welche Homogenbereiche sind für den Abschnitt [km] maßgeblich, und nach welcher Position wird Bodenaustausch bei Torfmächtigkeiten über [x] m vergütet?" / EN "Is the soil report [date] part of the contract? Which Homogenbereiche govern section [km], and under which item is soil replacement paid for peat thicker than [x] m?"
- **Disciplines**: GEO, BBB, SUR, EST.

### 6. Wasserhaltung / dewatering (open/closed, treatment, discharge)
- **Check**: lump sum vs per m/per day; design responsibility; permit holder; discharge limits (iron, solids); pumping duration basis; groundwater levels and seasonal assumption.
- **Traps**: lump-sum dewatering "für alle Grundwasserverhältnisse"; treatment plant not in LV; discharge permit conditions after bid.
- **Legal treatment**: groundwater = Baugrund; design risk if contractor designs → PI insurance; permit conditions beyond application docs → change.
- **Pricing input**: duration risk (per-day item missing → EoT costs), treatment scope.
- **RFI**: DE "Welche Grundwasserstände (Bemessungswasserstand) liegen der Ausschreibung zugrunde? Wer ist Inhaber der wasserrechtlichen Erlaubnis, und werden darin festgesetzte Einleitgrenzwerte über die Antragsunterlagen hinaus gesondert vergütet?" / EN "Which design groundwater levels underlie the tender? Who holds the water-law permit, and are discharge limits beyond the application documents paid separately?"
- **Disciplines**: GEO, ENV, EST.

### 7. Kampfmittel / UXO
- **Check**: clearance by client before handover? probing by contractor? standby inclusion; KMBD certificate as precondition for start.
- **Traps**: "Kampfmittelfreiheit ist vom AN sicherzustellen" without suspect-area data; clearance-crew standby unpaid.
- **Legal treatment**: Baugrund/client sphere; unquantified transfer in AGB → zweifelhaft; hindrance and § 642 if site not released.
- **Pricing input**: included standby days; probing quantities.
- **RFI**: DE "Liegt eine Luftbildauswertung/Kampfmittelvorerkundung für die Trasse vor? Wird die Trasse vor Übergabe vom AG kampfmittelfrei übergeben, oder sind Sondierungen vom AN durchzuführen (Position)?" / EN "Is there an aerial-photo UXO assessment for the route? Will the client hand over the route cleared, or does the contractor probe (which item)?"
- **Disciplines**: HSE, GEO, PLN.

### 8. Archäologie / archaeology
- **Check**: prospection timing (ahead of spread?), who pays rescue excavation (Verursacherprinzip of the Land typically hits the client/project owner), excavator provision items, standby inclusion, retention tied to authority release.
- **Traps**: retention or acceptance tied to authority release (outside contractor control); "Baggergestellung" not in LV.
- **Legal treatment**: client sphere; objective release criteria; § 642 for default periods.
- **Pricing input**: excavator provision, standby days, relocation.
- **RFI**: DE "Wann und durch wen erfolgt die archäologische Prospektion im Verhältnis zum Bauablauf? Nach welcher Position werden Baggergestellung und Wartezeiten bei Befunden vergütet?" / EN "When and by whom is archaeological prospection done relative to construction? Under which item are excavator provision and waiting times for finds paid?"
- **Disciplines**: ENV, PLN, EST.

### 9. Genehmigungen / permits and Nebenbestimmungen
- **Check**: split client permits (Planfeststellung, water law, crossings) vs contractor permits (traffic orders, temporary works); bid basis = application documents?; time windows (species, felling, soil).
- **Traps**: "Auflagen der Genehmigungen sind einzukalkulieren" while permit not yet issued.
- **Legal treatment**: conditions beyond the documents at bid date = change (§ 2(5)/(6), § 650b); state priced revision in a neutral list (no condition).
- **Pricing input**: permit-condition EV.
- **RFI**: DE "Bitte bestätigen Sie, dass Nebenbestimmungen der noch zu erteilenden Genehmigungen, die über die Antragsunterlagen [Stand] hinausgehen, als geänderte oder zusätzliche Leistungen vergütet werden." / EN "Please confirm that conditions of permits yet to be issued that go beyond the application documents [revision] are paid as changed or additional work."
- **Disciplines**: ENV, HSE, XNG.

### 10. Beigestelltes Material / free-issue pipe, bends, valves
- **Check**: point of risk transfer, receipt inspection, hidden-defect allocation, storage, insurance (CAR coverage of free-issue material), delivery schedule as client obligation.
- **Traps**: full custody risk incl. weather and marking loss; late complaints excluded; late delivery = no EoT.
- **Legal treatment**: late delivery = client's cooperation duty → § 642 / § 6; risk wording → clause matrix; hidden defects to client.
- **Pricing input**: custody EV (value × loss probability), CAR deductible, inspection crew.
- **RFI**: DE "Ist das beigestellte Rohrmaterial in der Bauleistungsversicherung mitversichert? Welche Liefertermine gelten als verbindliche Mitwirkung des AG?" / EN "Is free-issue pipe covered by the CAR policy? Which delivery dates are binding client obligations?"
- **Disciplines**: PIP, PRC, EST.

### 11. Planungsleistungen / design by contractor (HDD, microtunnel, temporary works, casing statics)
- **Check**: scope of design, approval by client ≠ transfer of responsibility, PI insurance requirement, design standard (DVGW GW 321, DWA-A 125, DIN 4124).
- **Traps**: functional description + fixed price + full ground risk = design-and-build risk without ground data.
- **Legal treatment**: § 650p ff. for design subcontracts; cap design liability to PI cover; back-to-back with specialist sub.
- **Pricing input**: PI premium, design fee, redesign contingency.
- **RFI**: DE "Welche Planungsleistungen sind für die Querung [ID] vom AN zu erbringen, und welche Baugrunddaten (Bohrungen im Bohrkorridor) stellt der AG bei?" / EN "Which design services does the contractor provide for crossing [ID], and which ground data (boreholes in the drilling corridor) does the client supply?"
- **Disciplines**: XNG, trenchless, GEO.

### 12. Kreuzungen / crossings with third-party assets (roads, rail, live HP lines)
- **Check**: crossing agreements (who signs, who pays fees and supervision), protection instructions of operators, hand-dig zones, liability clauses of third parties flowed down.
- **Traps**: third-party agreements (rail, motorway) impose unlimited liability and indemnities directly on the contractor.
- **Legal treatment**: flow-down in clause matrix; insurance check; cap.
- **Pricing input**: supervision fees, insurance top-up.
- **RFI**: DE "Bitte übermitteln Sie die Kreuzungsvereinbarungen bzw. Auflagen der Leitungs- und Straßenbaulastträger, soweit sie Pflichten oder Haftungsregelungen für den AN enthalten." / EN "Please provide crossing agreements/conditions of utility and road owners insofar as they impose duties or liability on the contractor."
- **Disciplines**: XNG, HSE, CAB.

### 13. Rohrverlegung, Schweißen, ZfP / laying, welding, NDT
- **Check**: acceptance criteria and repair-rate responsibility, NDT by whom (client third party?), standby for NDT results, WPS/WPQR evidence at bid.
- **Traps**: "Reparaturen auf Kosten des AN" fine; but waiting for client NDT = client sphere.
- **Legal treatment**: hold points as cooperation duties of client (§ 642).
- **Pricing input**: none legal beyond standby.
- **RFI**: DE "Wer führt die ZfP durch, und innerhalb welcher Frist liegen die Befunde vor?" / EN "Who performs NDT, and within what time are results available?"
- **Disciplines**: PIP, welding/NDT, PLN.

### 14. Druckprüfung, Trocknung, Molchen / pressure test, drying, pigging
- **Check**: water source and discharge (permit holder), expert (Sachverständiger) attendance as client duty, test-section definition, acceptance link.
- **Traps**: test acceptance as precondition for payment but expert scheduling by client.
- **Legal treatment**: partial acceptance per test section (ask); default of client to attend → § 642.
- **RFI**: DE "Wird nach erfolgreicher Druckprüfung je Prüfabschnitt eine Teilabnahme durchgeführt?" / EN "Will a partial acceptance be made per pressure-test section after a successful test?"
- **Disciplines**: PIP, ENV, PLN.

### 15. Rekultivierung, Pflege, Folgebewirtschaftung / reinstatement and aftercare
- **Check**: duration of aftercare (1–3 years), acceptance of reinstatement by BBB/landowner, landowner claims (Flurschäden) – who pays.
- **Traps**: acceptance of the whole works delayed until aftercare ends → warranty start and bond release shift.
- **Legal treatment**: separate acceptance of pipeline vs reinstatement; landowner claims allocation.
- **Pricing input**: financing of late final balance; aftercare escalation.
- **RFI**: DE "Bitte bestätigen Sie, dass die Abnahme der Rohrleitung unabhängig von der Abnahme der Rekultivierungs- und Pflegeleistungen erfolgt." / EN "Please confirm that acceptance of the pipeline is independent of acceptance of reinstatement and aftercare."
- **Disciplines**: BBB, ENV, EST.

### 16. Dokumentation / as-built, Abnahmeunterlagen
- **Check**: documentation as acceptance condition; third-party declarations (landowners, authorities) as condition.
- **Traps**: acceptance conditional on certificates the contractor cannot force.
- **Legal treatment**: § 640(2) deemed acceptance fallback; objective list in contract.
- **RFI**: DE "Bitte übermitteln Sie die abschließende Liste der Abnahmeunterlagen; Erklärungen Dritter, auf die der AN keinen Einfluss hat, bitten wir nicht als Abnahmevoraussetzung vorzusehen." / EN "Please provide the final list of acceptance documents; we ask that declarations of third parties outside the contractor's control not be an acceptance condition." (negotiation phase only – in the bid, ask neutrally.)
- **Disciplines**: SUR, PIP.

### 17. Stundenlohnarbeiten / daywork
- **Check**: rates per category, approval before start (§ 2(10) VOB/B), sheet return deadlines (§ 15(3) VOB/B: 6 Werktage).
- **Traps**: daywork only if ordered in writing; unsigned sheets lost.
- **Legal treatment**: procedure in execution set-up (LOD 400).
- **Disciplines**: EST, SCM.

### 18. Sicherheiten, Versicherung, Preisgleitung as LV/forms
- **Check**: bond forms (wording: first demand? § 768 waiver? expiry?), insurance limits and certificates with the bid, escalation forms (Formblatt 225 type) or absence.
- **Traps**: bond forms attached only after award; insurance certificate required with bid at higher limits than held.
- **Legal treatment**: clause matrix; treasury/broker confirmation before submission.
- **Pricing input**: WE-5 (METHODS).
- **RFI**: DE "Bitte übermitteln Sie die Bürgschaftsformulare. Bestätigen Sie, dass Bürgschaften nicht auf erstes Anfordern zu stellen sind und befristet werden können." / EN "Please provide the bond forms. Confirm that bonds are not payable on first demand and may carry an expiry date."
- **Disciplines**: EST, treasury.

### 19. Nachunternehmer / subcontracting clauses and forms
- **Check**: own-performance quota, consent procedure, named subs with bid, flow-down obligation, compliance forms (MiLoG, AEntG, SOKA-BAU, § 48b EStG, LkSG codes).
- **Traps**: consent "at client's discretion" late; total flow-down impossible in the market.
- **Legal treatment**: back-to-back sheet; Eignungsleihe declarations (joint liability may be required).
- **RFI**: DE "Bitte bestätigen Sie, dass die im Angebot benannten Nachunternehmer mit Zuschlag als zugestimmt gelten." / EN "Please confirm that subcontractors named in the offer are deemed approved upon award."
- **Disciplines**: SCM, PRC.

### 20. Termine, Vertragsstrafe, Bauzeit / time, milestones, penalties
- **Check**: start/finish/milestones, whether periods run from award or fixed dates, penalty base and cap, EoT clause, weather and species windows.
- **Traps**: fixed calendar dates + late award; milestone penalties on total sum.
- **Legal treatment**: WE-4, WE-10; reservation at acceptance; § 6 notice discipline.
- **RFI**: DE "Verschieben sich die Ausführungsfristen entsprechend, wenn der Zuschlag nach dem [Datum] erteilt wird?" / EN "Will the execution periods shift accordingly if award is made after [date]?"
- **Disciplines**: PLN, EST.

Vorbereitende Einschätzung – Prüfung durch eine zugelassene Rechtsanwältin / einen zugelassenen Rechtsanwalt erforderlich.
