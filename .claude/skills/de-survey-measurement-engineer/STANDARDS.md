# STANDARDS – Survey, quantity and measurement register (SUR)

> Always **verify the current edition** (DIN Media / DVGW / BASt / GAEB) before quoting. The contract (LV long text, ZTV/BVB, client survey and CAD specification) overrides every general rule below. Precedence for measurement: LV long text → contract-specific Aufmaßregeln/ZTV → ATV DIN 183xx Abschnitt 5 → DIN 18299 Abschnitt 5 → REB-VB (calculation technique only).
> Status column: [F] confirmed by a source listed in §9 · [verify] edition/value from experience, not re-checked.

## 1 Contract and billing (VOB, BGB)
| No. | Title DE / EN | Governs for SUR | Key clauses / values | Edition |
|---|---|---|---|---|
| VOB/B (DIN 1961) | Allgemeine Vertragsbedingungen für die Ausführung von Bauleistungen / General conditions of contract | Billing, quantities, variations | §2(2) payment = EP × executed qty; **§2(3) Nr. 2: > 110 % of LV qty → new EP for the excess on request**; **Nr. 3: < 90 % → EP increase for the executed qty unless compensated by Mehrmengen elsewhere** (fixed-cost recovery); Nr. 4 dependent lump-sum items; §2(5) changed work; §2(6) additional work (announce before start); §2(8) unordered work; §14(1) prüfbare Rechnung with Mengenberechnungen, Zeichnungen, Belege; **§14(2) Feststellungen "dem Fortgang der Leistung entsprechend möglichst gemeinsam"; contractor must request joint measurement in time for work that is hard to measure later**; §14(3) Schlussrechnung within 12 Werktage (+ 6 per further 3 months of execution time); §14(4) client may prepare the account at contractor's cost; §15 Stundenlohn (daily lists, return within 6 Werktage); §16(3) final payment ≤ 30 days (max 60) after receipt | 2016 [verify – no newer VOB/B found 12/2026] |
| VOB/A §§ 7, 13, 16 (and EU sections) | Vergabe- und Vertragsordnung Teil A | LV structure, bid form, exclusion | Bidder must not change the Vergabeunterlagen (§13(1) Nr. 5) → X84 with unchanged OZ/units/qty; missing prices → exclusion; mixed calculation (Auf- und Abpreisen) → exclusion if not cleared | 2019 [verify] |
| BGB §§ 650a–650v | Bauvertragsrecht | Fallback where VOB/B silent | §650c pricing of ordered changes: actual required costs + reasonable surcharges, or Urkalkulation (rebuttable) | 2018 |
| DIN 18299 | VOB/C ATV – Allgemeine Regelungen für Bauarbeiten jeder Art / General rules | General measurement Abschnitt 5 | Quantities from drawings where executed per drawing, else from actual dims; Übermessungsregeln default | 2023-09 [F] (Ergänzungsband 2023 in force 01.10.2023) |

## 2 VOB/C trade standards – measurement (Abschnitt 5)
| No. | Title DE / EN | SUR use | Practice values (check contract) | Edition |
|---|---|---|---|---|
| DIN 18300 | Erdarbeiten / Earthworks | trench excavation, Homogenbereiche, backfill, topsoil | Volume from dimensions of the excavation as designed incl. slopes/working space per DIN 4124; Homogenbereiche replace Bodenklassen since 2015/2016; Aushub separately per HB; Bodenaustausch by profile; Oberbodenabtrag m² or m³ | 2019-09 [F] (2023 Ergänzung [verify]) |
| DIN 18303 | Verbauarbeiten / Shoring | sheet piles, trench boxes | Sheet-pile wall in m² wall area (length × driven/visible height per LV); Grabenverbau m² of supported face or m of trench | 2019-09 [verify] |
| DIN 18305 | Wasserhaltungsarbeiten / Dewatering | wells, wellpoints, drains, pumping | Wells/filters per St or m depth; operation per d/h of each plant; discharge lines per m; Vorhaltung per d | 2019-09 [verify] |
| DIN 18307 | Druckrohrleitungsarbeiten außerhalb von Gebäuden / Pressure pipelines outside buildings | pipe metres | Pipe length along axis, fittings übermessen; some state ZTVs add allowance per fitting (≤ DN 200: 1 m, DN 200–300: 2 m, > DN 300: 3 m) [F Bavarian LB] | 2019-09 [verify] |
| DIN 18319 | Rohrvortriebsarbeiten / Pipe jacking | microtunnel, Direct Pipe, auger | Length between shaft inner faces or PPA/PPE as LV defines; shafts per St | 2019-09 [verify] |
| DIN 18324 | Horizontalspülbohrarbeiten / HDD | HDD | Length along drilled path entry–exit (or horizontal projection – check) | 2019-09 [verify] |
| DIN 18313 | Schlitzwandarbeiten mit stützenden Flüssigkeiten | rarely | – | – |
| DIN 18315–18318 | Verkehrswegebau – Oberbau, Pflaster | reinstatement of roads | m² by layer; sawcut m | 2019-09 [verify] |
| DIN 18320 | Landschaftsbauarbeiten / Landscaping | recultivation, hedges, trees | m², St | 2019-09 [verify] |
| DIN 18322 | Kabelleitungstiefbauarbeiten / Cable trench works | ducts/cables in corridor | m per trench/duct as LV | 2019-09 [verify] |
| DIN 18326 | Renovierungsarbeiten an Entwässerungskanälen | drains crossing (repairs) | – | [verify] |

## 3 Calculation technique and data exchange
| No. | Title | SUR use | Key content | Edition |
|---|---|---|---|---|
| REB-VB 23.003 | Allgemeine Mengenberechnung / General quantity calculation | Aufmaß sheets, X31 | 26 standard formulas, line referencing; basis of GAEB X31 | 2009 [F] |
| REB-VB 22.013 | Rauminhalte und Oberflächen aus Prismen / Volumes from prisms | DTM volume (TIN) | volume between two surfaces via prisms | [F listed] |
| REB-VB 21.003 / 21.013 / 22.003 | Massenberechnung aus Querprofilen / cross-section methods [verify numbering] | trench and embankment volumes from cross-sections | average-end-area along chainage | [verify] |
| GAEB DA XML 3.3 | Datenaustausch Bau | LV/bid/award/billing | **X81** Leistungsbeschreibung, **X82** Kostenanschlag, **X83** Angebotsaufforderung, **X84** Angebotsabgabe, **X85** Nebenangebot, **X86** Auftragserteilung, **X89/X89B** Rechnung/BIM billing, **X31** Mengenermittlung (REB 23.003), X93–X97 trade/price-request phases [verify] | 3.3 (2021) [F]; earlier GAEB 90 D8x/P8x still met |
| STLB-Bau / StLK | Standardleistungsbuch / Standardleistungskatalog (roads) | text standards for LV positions | e.g. LB 009, LB 012 (StLK), Leitungsbau LB 2xx | [verify] |
| DIN EN ISO 19650 / BIM | BIM information management | model-based quantity (5D) | IFC quantity sets, X89B link | [verify] |

## 4 Engineering survey and geodesy
| No. | Title DE / EN | SUR use | Key values | Edition |
|---|---|---|---|---|
| DIN 18709-1…6 | Begriffe, Kurzzeichen der Vermessung / Terms | terminology | – | [verify] |
| DIN 18710-1 | Ingenieurvermessung – Allgemeine Anforderungen / Engineering survey – general | accuracy classes (Genauigkeitsstufen L1–L5, H1–H5) | specify σ per task | 2010-09 [verify] |
| DIN 18710-2 | – Aufnahme / Survey (data capture) | Urgelände, as-built | – | 2010-09 [verify] |
| DIN 18710-3 | – Absteckung / Setting-out | axis, strip, pits | – | 2010-09 [verify] |
| DIN 18710-4 | – Überwachung / Monitoring | settlement of existing lines, sheet piles, subsidence | – | 2010-09 [verify] |
| AdV/Länder Raumbezug | ETRS89/UTM (EPSG:25832 zone 32N, 25833 zone 33N); DHHN2016 (NHN heights); GCG2016 quasigeoid; DREF91(R2016) | single frame for design, machine control and as-built | UTM k0 = 0.9996 → grid shorter than ground by ≤ 400 ppm at central meridian (see METHODS §3) | [F] |
| SAPOS HEPS / GPPS | Länder positioning service | RTK correction | HEPS: 1–2 cm position, 2–3 cm ellipsoidal height; NHN height via GCG2016 3–6 cm (σ) in favourable conditions; GCG2016 ≈ 1 cm lowland, 2 cm mountains; GPPS post-processing mm–cm [F] |
| Landesvermessungsgesetze (e.g. NVermG, VermKatG NRW) | Survey and cadastre law | boundary marks in the strip; only ÖbVI/Kataster office may re-establish | Grenzzeichen: record before stripping, protect or re-establish (cost per point) | [verify per Land] |
| DGUV Information 201-xxx / RSA 21 | Safety on roads | survey on live roads | traffic plan for survey works | [verify] |

## 5 Operator documentation (gas, water, general)
| No. | Title DE / EN | SUR use | Key content | Edition |
|---|---|---|---|---|
| DVGW GW 120 | Netzdokumentation in Versorgungsunternehmen / Network documentation (= VDE-AR-N 4201) | as-built content, plan types, accuracy | complete, legible, correct, current; Bestandsplan, Übersichtsplan; topology | 2021-12 [F] |
| DVGW GW 130 | Qualitätssicherung der Netzdokumentation | QA of as-built data handover | checks, KPIs | 2024-11 [F] |
| DVGW G 463 | Gashochdruckleitungen aus Stahlrohren > 16 bar – Planung und Errichtung | documentation, cover, test sections, weld records | cover normally ≥ 1.0 m (check operator); weld/pipe traceability; edition 2021-10 + Korrektur 2021-11; newer 2026-06 edition listed [F – check which applies] |
| GasHDrLtgV | Gashochdruckleitungsverordnung | expert (Sachverständiger) acceptance needs complete documentation | §§ on Anzeige/Prüfung [verify] | 2011 (am.) |
| DVGW G 466-1 | Betrieb Gasleitungen > 5 bar (operation) | handover data, markers | – | [verify] |
| DVGW W 400-1 / W 400-2 | Technische Regeln Wasserverteilungsanlagen – Planung / Bau und Prüfung | water mains: cover, documentation, test sections | – | [verify] |
| DIN EN 805 | Wasserversorgung – Anforderungen an Systeme und Bauteile außerhalb von Gebäuden | test sections, documentation | – | 2000 [verify] |
| DVGW GW 15 / GW 381 / GW 125 | (pipeline construction, utility-line trenching, trees) | trench profiles near utilities, protection | – | [verify] |
| Operator standards (RN/GL-type) | client survey spec, CAD/GIS standard | **governs**: point codes, layer names, tolerances, file formats (DWG/DXF, SHP/GeoPackage, CSV), per-weld attributes | request at tender (RFI) |

## 6 Mining and subsidence
| No. | Title | SUR use | Key content |
|---|---|---|---|
| BBergG §§ 63–64, 110–125 | Bundesberggesetz | Risswerk by Markscheider; Bergschäden, Anpassungspflicht | mine survey data, Bergschadensvermutung (§120) [verify] |
| MarkschBergV | Markscheider-Bergverordnung | mine-survey duties | data release, epochs [verify] |
| Betriebsplan conditions | mine operator site rules | survey works inside the mine area | permits to work, escorts |

## 7 Related technical rules used for quantity checks
| No. | Title | SUR use | Key values |
|---|---|---|---|
| DIN 4124 | Baugruben und Gräben – Böschungen, Verbau, Arbeitsraumbreiten | trench geometry for billing profile | unsupported slopes without calc: ≤ 45° non-cohesive, ≤ 60° stiff cohesive, ≤ 80° rock; vertical ≤ 1.25 m; working space (pipe OD d): sloped β ≤ 60°: b = d + 0.40 m; supported or β > 60°: d ≤ 0.40 → d + 0.40; ≤ 0.80 → d + 0.70; ≤ 1.40 → d + 0.85; > 1.40 → d + 1.00 [verify table] | 2012-01 [F] |
| DIN 18196 / DIN 18300 Homogenbereiche | soil classification | HB per chainage | – |
| DIN 19639 / DIN 19731 | soil protection on construction sites | topsoil strip, windrows, reinstatement m² | – |
| DIN EN 1594 / DIN EN 1610 | gas pipelines > 16 bar / sewer laying | bedding and cover references | [verify] |

## 8 Case law SUR must know (LAW decides)
| Case | Holding (short) | SUR consequence |
|---|---|---|
| BGH 08.08.2019 – VII ZR 34/18 | §2(3) Nr. 2: if parties do not agree, new EP for Mehrmengen = **actual required costs + reasonable surcharges**, not Urkalkulation | Under-measured LV items are not a windfall at bid EP; document actual cost of Mehrmengen |
| BGH 21.11.2019 – VII ZR 10/19 | confirms 2019 line for §2(3) adjustment | same |
| BGH 18.05.2004 – X ZB 7/04 | mixed calculation (shifting cost between items) → bid exclusion if unclear | no "Auf-/Abpreisen" based on SUR deltas |
| BGH 19.06.2018 – X ZR 100/16 | speculative pricing in expected-Mehrmengen items can make a bid excludable | flag, do not exploit |
| BGH 18.12.2008 – VII ZR 201/06 | grossly excessive EP for Mehrmengen can be sittenwidrig (§138 BGB) [verify] | same |

## 9 Sources (accessed 2026-12-05)
- GAEB DA XML phases X80–X86, X31 = REB 23.003 quantity file: https://www.streit-software.de/wissen/gaeb-formate ; https://www.kpluss.com/.downloads/suppliers/leitfaden-datenaustausch-im-ava-prozess-v2.0.pdf ; GAEB 3.3 BIM-ready: https://www.dangl-it.com/articles/support-for-the-new-bim-ready-gaeb-xml-version-33/ (gaeb.de not reachable from the session – [verify] full phase list there)
- REB 23.003 Ausgabe 2009, 26 formulas; 22.013: https://portal.brz365.eu/online-hilfe/reb-mengenermittlung/grundlagen ; https://www.bauprofessor.de/reb/
- DVGW GW 120 (2021-12): https://www.dinmedia.de (technical rule dvgw-gw-120/349378955); GW 130 (2024-11): https://www.mettenmeier.de/wp-content/uploads/2026/01/seminar-gw130-qualitaetssicherung-der-netzdokumentation.pdf
- DVGW G 463 editions: https://www.dinmedia.de/en/technical-rule/dvgw-g-463/346790759 ; https://www.dinmedia.de/resource/blob/1293164/5fe9d70f9911295f0aa6f7c2c3d6aba8/korrekturblatt-zu-dvgw-g-463-2026-06-data.pdf
- DIN 18299:2023-09: https://www.dinmedia.de/de/norm/din-18299/369847346 ; Ergänzungsband 2023: https://forum-verlag.com/fachwissen/bau-und-gebaeudemanagement/neuer-ergaenzungsband-der-vobc-was-aendert-sich
- DIN 18300:2019-09: https://www.dinmedia.de/de/norm/din-18300/310840319 ; DIN 4124 slopes: https://www.dguv.de/medien/fb-bauwesen/sachgebiete/tiefbau/baugruben/bauportal_06_18_sicheres-arbeiten-in-baugruben.pdf
- Fitting allowance (Bavarian state LB): https://www.bauministerium.bayern.de/assets/stmi/vum/strasse/bauunderhalt/49_lb909.pdf
- SAPOS HEPS/GCG2016 accuracy: https://lvermgeo.rlp.de/fileadmin/lvermgeo/pdf/produktblaetter/SAPOS_HEPS.pdf ; https://lvermgeo.rlp.de/fileadmin/lvermgeo/pdf/faltblaetter_broschueren/Quasigeoidmodell_Rheinland_Pfalz.pdf ; https://ldbv.bayern.de/mam/ldbv/dateien/sapos_anwendungshinweise.pdf
- BGH VII ZR 34/18: https://rewis.io/urteile/urteil/kwo-08-08-2019-vii-zr-3418/ ; VII ZR 10/19: https://rewis.io/urteile/urteil/ja0-21-11-2019-vii-zr-1019/ ; X ZB 7/04: https://dejure.org/2004,20 ; X ZR 100/16: https://rewis.io/urteile/urteil/lm2-19-06-2018-x-zr-10016/
- UAV accuracy (LiDAR < 2.5 cm, P4 RTK 3/5 cm without GCP): https://repositum.tuwien.at/handle/20.500.12708/224488 ; https://enterprise-insights.dji.com/de/blog/alles-uber-drohnen-vermessungen ; DVW UAS guideline: https://dvw.de/api/assets/downloads/ev/leitfaden_uasgis_v1.0.pdf
