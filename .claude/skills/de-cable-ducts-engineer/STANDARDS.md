# CAB – Standards register (cables, ducts, CP cabling, interference, earthing)

Status column: editions found in DIN/DVGW catalogue searches on 2026-12-05 are marked "checked 2026-12"; all other editions are from working knowledge and marked **[verify edition]**. Numeric values from paywalled texts are working values used in German practice, marked **[verify]** – read the original before you put them in a submittal. The contract (LV, operator standards e.g. RN/GL/TR series, ZTV) overrides everything here.

## A. Interference, AC/DC corrosion, CP

| No. | Title DE / EN | Governs for CAB | Key clauses / values used in practice | Edition |
|---|---|---|---|---|
| DVGW GW 22-1 (= AfK-Empfehlung Nr. 3-1) | Maßnahmen beim Bau und Betrieb von Rohrleitungen im Einflussbereich von Hochspannungs-Drehstromanlagen und Wechselstrombahnanlagen / Measures for pipelines in the influence of HV three-phase and AC railway systems | when an interference study is needed; limits for touch/interference voltage during operation and faults; construction measures | Long-term (operation) interference voltage limit **60 V** (older AfK 3: 65 V) [verify]; short-term fault ≤ 0.5 s **1,000 V** orientation [verify]; measures from 60 V | 2025-09 per DIN listing (successor of GW 22:2014-02) – checked 2026-12 |
| DVGW GW 22-2 … GW 22-4 (= AfK 3-2 … 3-4) | Parts on assessment, constructive reduction measures (GW 22-3: "Konstruktive Maßnahmen zur Reduzierung der Wechselspannungsbeeinflussung von Rohrleitungen"), measurement | mitigation design: earthing, decouplers, insulating joints | earthing via decoupler, gradient control | 2024-12 – checked 2026-12 (titles of -2/-4 [verify]) |
| DVGW GW 22-5 | Gefährdungspotenziale und Maßnahmenkonzepte bei Arbeiten an hochspannungsbeeinflussten Rohrleitungen / Hazards and concepts for working on HV-influenced pipelines | **construction-phase HV earthing concept**, work on strings near HV lines | temporary earthing both ends, equipotential mats, bonding of plant | 2024-12 (replaces GW 22-B1:2017) – checked 2026-12 |
| DIN EN 50443 (VDE 0845-8) | Auswirkungen elektromagnetischer Beeinflussungen von Hochspannungswechselstrombahnen und/oder Hochspannungsdrehstromanlagen auf Rohrleitungen / Effects of EM interference on pipelines caused by HV AC traction and/or power systems | inductive, conductive, capacitive coupling; limits for persons, pipeline damage (coating stress), connected equipment; interference distance | Long-term 60 V; short-term touch voltage limit depends on fault duration (≈ 1,000 V for t ≤ 0.5 s in DE practice); coating stress ~1–2 kV (PE coating higher) [verify] | 2012 (EN 50443:2011) – checked 2026-12 |
| DIN EN ISO 18086 | Korrosion von Metallen und Legierungen – Bestimmung der Wechselstromkorrosion – Schutzkriterien / AC corrosion – protection criteria | AC corrosion criteria for CP pipelines | Step 1: U_ac ≤ **15 V** (target 4 V in low-ρ soil [verify]); Step 2: J_ac < **30 A/m²** on 1 cm² coupon, or J_ac/J_dc < 5 (if J_ac > 30), or J_dc < 1 A/m² [verify]; J_ac ≈ 8U/(ρπd) | EN ISO 18086:2020 (ISO 18086:2019) – checked 2026-12 |
| DVGW GW 28 (= AfK-Empfehlung Nr. 11) | Beurteilung der Korrosionsgefährdung durch Wechselstrom bei kathodisch geschützten Stahlrohrleitungen und Schutzmaßnahmen / AC corrosion risk assessment of CP steel pipelines and protection measures | German AC-corrosion criteria (E_on, U_ac, J_ac) and mitigation | criteria on switch-on potential E_on and U_ac; modified criteria in Beiblatt 1 | 2014-02 + correction 2020-03; AfK 11-B1:2018-04 – checked 2026-12 |
| DIN EN 15280 | Beurteilung der Korrosionswahrscheinlichkeit durch Wechselstrom an erdverlegten Rohrleitungen / AC corrosion likelihood of buried pipelines | predecessor/companion to ISO 18086 | – | 2013-12 [verify status] |
| DIN EN ISO 15589-1 | Kathodischer Korrosionsschutz von Rohrleitungssystemen – Teil 1: Rohrleitungen an Land / CP of pipeline systems – on-land pipelines | CP criteria, test stations, IJs, current demand, CP commissioning | protection criterion E_IR-free ≤ −850 mV CSE (−950 mV anaerobic/≥ 40 °C); test station spacing guidance; design current density | 2017 [verify edition] |
| DIN EN 13509 | Messverfahren für den kathodischen Korrosionsschutz / CP measurement techniques | on/off, IR-free, DCVG, CIPS, coupons | – | [verify edition] |
| DIN EN 50162 (VDE 0150) | Schutz gegen Korrosion durch Streuströme aus Gleichstromanlagen / Protection against stray-current corrosion from DC systems | DC stray current assessment, drainage | potential-shift criteria for interference on unprotected / CP-protected structures – read values from the standard [verify] | 2005-05 – being replaced by DIN EN ISO 21857 – checked 2026-12 |
| DIN EN ISO 21857 | Erdöl-, petrochemische und Erdgasindustrie – Vermeidung von Korrosion an Rohrleitungssystemen durch Streuströme / Prevention of corrosion on pipeline systems influenced by stray currents | DC (and AC) stray current acceptance criteria, monitoring | Section 8 acceptance criteria for steel [verify values] | ISO 21857:2021, DIN draft 2022 – checked 2026-12 |
| DIN EN 50122-2 (VDE 0115-4) | Bahnanwendungen – Ortsfeste Anlagen – Teil 2: Schutzmaßnahmen gegen Streuströme von Gleichstrombahnen / Railway applications – stray current from DC traction | crossings/paralleling of DC railways (tram, S-Bahn DC) | operator coordination | [verify edition] |
| DVGW GW 10 | Kathodischer Korrosionsschutz (KKS) erdverlegter Lagerbehälter und Stahlrohrleitungen – Inbetriebnahme und Überwachung / CP commissioning and monitoring | commissioning measurements, intervals | – | [verify edition/title] |
| DVGW GW 12 | Planung und Einrichtung des KKS für erdverlegte Lagerbehälter und Stahlrohrleitungen / CP planning and installation | test stations, IJs, cabling practice | – | [verify edition] |
| DVGW GW 16 / GW 27 | Fernüberwachung des KKS / remote monitoring; KKS-Messtechnik | remote monitoring units in test posts and stations | – | [verify numbers and titles] |
| DVGW GW 24 (= AfK 5) | KKS in Verbindung mit explosionsgefährdeten Bereichen / CP and hazardous areas | IJs/spark gaps and test cabinets in Ex zones at stations | Ex-rated spark gaps; no open IJs in Ex zone 1 | [verify] |
| DVGW GW 9 | Beurteilung der Korrosionsbelastungen von erdüberdeckten Rohrleitungen und Behältern aus Stahl / soil corrosivity assessment | soil ρ, corrosivity classes | – | [verify edition] |
| DVGW GW 15 / DIN EN 12068 / DIN EN 10288-10290 | Nachumhüllung / field-joint coating; PE/GRP coatings | holiday test voltages for coatings | holiday detection ≈ 5 kV/mm + 5 kV, PE max 25 kV [verify per coating standard] | [verify] |
| Operator-specific (e.g. RN 7xx / TR KKS) | test point, pipe-contact (stud welding, pin brazing), IJ, injection test, holiday test standards | govern details | often **ru ≥ 10⁸ Ωm²** for new 3LPE lines [verify spec] | tender set – often missing → RFI |

## B. Earthing, HV safety, lightning

| No. | Title DE / EN | Governs | Key values | Edition |
|---|---|---|---|---|
| DIN EN 50522 (VDE 0101-2) | Erdung von Starkstromanlagen mit Nennwechselspannungen über 1 kV / Earthing of power installations > 1 kV AC | station earthing, touch/step voltage vs fault duration, global earthing | permissible touch voltage U_Tp curve: ≈ 80 V at 1 s … ≈ 500 V at 0.1 s [verify table]; earth electrode materials | 2011-11 [verify] |
| DIN EN 61936-1 (VDE 0101-1) | Starkstromanlagen mit Nennwechselspannungen über 1 kV / Power installations > 1 kV | MV cable installations, clearances | – | [verify] |
| DIN VDE 0100-540 | Errichten von Niederspannungsanlagen – Erdungsanlagen und Schutzleiter / LV earthing arrangements | station LV earthing, equipotential bonding | – | [verify] |
| DIN 18014 | Fundamenterder / foundation earth electrodes | station buildings/foundations | ring earth, 10 mm Ø / 30×3.5 mm steel | 2014-03 [verify] |
| DIN VDE 0151 | Werkstoffe und Mindestmaße von Erdern bezüglich der Korrosion / earth electrode materials vs corrosion | choice copper vs galvanised vs stainless vs zinc next to a CP line | copper electrodes near CP steel → galvanic coupling risk | [verify edition] |
| DIN EN 62305-1…4 (VDE 0185-305) | Blitzschutz / lightning protection | stations, cabinets | – | 2011 [verify] |
| DIN EN 62561-2 | Blitzschutzsystembauteile – Leiter und Erder / LPS components – conductors and earth electrodes | electrode/conductor products | – | [verify] |
| DIN VDE 0105-100 | Betrieb von elektrischen Anlagen / Operation of electrical installations | 5 safety rules; approach distances to live overhead lines | 110 kV danger zone ≈ 1.0 m, proximity zone 3.0 m; plant to keep ≥ 3 m (110 kV), 4 m (220 kV), 5 m (380 kV) [verify table] | [verify] |
| DGUV Vorschrift 3/4, DGUV Information 203-xxx | Elektrische Anlagen und Betriebsmittel; Arbeiten in der Nähe von Freileitungen | electrical safety, near-line work | – | [verify] |
| DVGW W 120-1, W 347 / DVGW W 116 | Qualifikationsanforderungen Bohr- und Brunnenbau; hygienische Anforderungen an Dichtmaterial | drilled deep earth electrodes/anodes through aquifers | certified driller, sealed borehole | [verify] |

## C. MV / LV cables

| No. | Title DE / EN | Governs | Key values | Edition |
|---|---|---|---|---|
| DIN VDE 0276-620 (HD 620) | Starkstromkabel – Energieverteilungskabel mit extrudierter Isolierung für Nennspannungen 3,6/6 (7,2) kV bis 20,8/36 (42) kV / Distribution cables 3.6/6–20.8/36 kV | cable types (N2XS(F)2Y, NA2XS(F)2Y), tests after installation | sheath test DC 4 kV/mm sheath, max 10 kV, 1 min (IEC 60229) [verify]; AC test after laying 0.1 Hz 3U₀ (e.g. 54 kV for 18/30 kV) up to 60 min, or U₀ 24 h [verify] | [verify] |
| DIN VDE 0276-1000 / IEC 60287 | Strombelastbarkeit / current rating | thermal check of backfill drying | ρ_th 1.0 K·m/W moist, 2.5 K·m/W dried zone | [verify] |
| DIN VDE 0278-629 / DIN EN 61442 | Garnituren / cable accessories, test methods | joints, terminations | – | [verify] |
| VDE-AR-N 4223 | Bau von Kabelanlagen mit Nennspannungen bis 30 kV / construction of cable installations ≤ 30 kV (FNN) | trench, bedding, pulling, cover, tape, documentation | cover 0.6–1.2 m; tape ≈ 0.3 m above cable; pulling min temperature per manufacturer | [verify edition] |
| DIN 18322 (VOB/C ATV) | Kabelleitungstiefbauarbeiten / cable civil works | billing rules, trench, sand bed | measurement rules per section 5 | VOB/C 2023 [verify] |

## D. Ducts, fibre, telecom

| No. | Title DE / EN | Governs | Key values | Edition |
|---|---|---|---|---|
| DIN 16874 | Rohre und Formstücke aus PE-HD für den Kabelschutz – Maße und technische Lieferbedingungen / PE-HD cable protection pipes – dimensions, delivery conditions | Da32–Da110 ducts (e.g. 50 × 4.6) | dimensions, ribbed/smooth, colour coding | 2018-09 [verify status] – checked 2026-12 |
| DIN 16876 | PE-HD Rohre und Formstücke für erdverlegte Kabelschutzrohrleitungen ohne Einbauzugspannung – Maße und technische Lieferbedingungen | larger cable protection pipes laid without tensile load | not for pull-in (HDD) without check | 2016-12 – checked 2026-12 |
| DIN EN 61386-24 | Elektroinstallationsrohrsysteme – Erdverlegte Rohrsysteme / Conduit systems buried underground | compression/impact classes | – | [verify] |
| IEC 60794-5 series / DIN EN IEC 60794-5-10 | Mikrorohr-Kabel und Mikrorohre für Einblasinstallation / microduct cabling for blown installation | micro-duct bundles, microcable | – | [verify] |
| IEC 60794-1-213 (Method F13) | Microduct pressure withstand | factory pressure withstand | – | 2024 ed.1 – checked 2026-12 |
| DIN VDE V 0800-740 (draft) | Leitfäden und Qualifizierungsschemata Breitband – Teil 740: Druckprüfung verlegter Mikrorohre / pressure test of laid microducts | **field pressure test** method for laid microducts | test pressure/duration/drop – read draft [verify] | draft 2026 – checked 2026-12 |
| VDE-AR-E 2888-100-24 | Prüfung der Einblasbarkeit von LWL-Mikro-/Minikabeln in Mikrorohre / blowability test | blowing qualification | – | 2022-12 – checked 2026-12 |
| DIN 18220 | Trenching-, Fräs- und Pflugverfahren zur Legung von Leerrohrinfrastrukturen und Glasfaserkabeln / Trenching, milling and ploughing for ducts and fibre | reduced-depth / alternative laying (outside pipe trench), counts as "regeltief" under TKG | depth, backfill, sealing of milled slot | 2023-08 – checked 2026-12 |
| DIN 1998 | Unterbringung von Leitungen und Anlagen in öffentlichen Flächen / Utilities in public areas | separation in public land | orientation ≥ 0.4 m parallel, ≥ 0.2 m crossing (0.3 m to gas) [verify] | 2018-07 [verify] |
| DVGW GW 315 | Hinweise für Maßnahmen zum Schutz von Versorgungsanlagen bei Bauarbeiten / Protection of utilities during construction | trial holes, hand digging, locating | – | [verify] |
| TKG §§ 125–127, 155 ff (DigiNetzG) | Telekommunikationsgesetz – Nutzung öffentlicher Wege, Mitverlegung / co-deployment | permission to lay fibre in public ways; co-deployment with publicly funded civil works | – | TKG 2021 [verify] |
| Operator duct standard (e.g. RN 62x) | Kabelschutzrohranlage, Schächte/Ringgruben | duct test (calliper, pressure), shaft spacing, documentation annexes | often not in tender set → RFI | – |

## E. Trenchless and pipeline context (for ducts in crossings)

| No. | Title | Relevance |
|---|---|---|
| DVGW GW 321 | Steuerbare horizontale Spülbohrverfahren für Gas- und Wasser-Rohrleitungen / HDD | small HDD for duct carriers; PE pull-in stresses [verify edition] |
| DVGW GW 322-1 / -2 | Grabenlose Auswechslung / Pressbohrverfahren | auger bores with duct carriers [verify] |
| DVGW GW 304 / DWA-A 125 | Rohrvortrieb und verwandte Verfahren / pipe jacking | ducts in casings/microtunnels |
| DIN 18319 / DIN 18324 | VOB/C Rohrvortriebsarbeiten / Horizontalspülbohrarbeiten | billing of duct drives |
| DVGW G 463 / GasHDrLtgV | Gashochdruckleitungen > 16 bar – Errichtung; Gashochdruckleitungsverordnung | protective strip, foreign-line crossings, CP mandatory, holiday-free coating |
| DVGW W 400-2 | Wasserverteilungsanlagen – Bau und Prüfung | water mains: CP optional, earthing separation |
| DIN EN 1610 | Einbau und Prüfung von Abwasserleitungen | air test method "L" used by analogy for DN90–DN250 crossing ducts |

## REFERENCES (accessed 2026-12-05)
- DIN catalogue entries found via web search for DVGW GW 22 (2014-02, partially replaced), GW 22-1 (2025-09), GW 22-3 and GW 22-5 (2024-12), AfK 11 / DVGW GW 28 (2014-02, correction 2020-03, AfK 11-B1 2018-04), DIN EN 50443, DIN EN ISO 18086, DIN EN 15280, DIN 18220:2023-08, DIN 16874, DIN 16876:2016-12, DIN EN 50162 / ISO 21857 – din.de / dinmedia.de listing pages (full texts paywalled; values not read).
- Lower Saxony ministry leaflet on DIN 18220 and § 127 TKG – mw.niedersachsen.de (search summary).
- DIN VDE V 0800-740 draft and VDE-AR-E 2888-100-24 – dinmedia.de / vde-verlag.de listings.
- IEC 60794-1-213:2024 – BSI / VDE-Verlag preview listings.
- Manufacturer duct literature (PE-HD Kabelschutzrohre, internal tightness test 6–9 bar / 15 min reported in one data sheet) – search summaries only, [verify].
- Solid-state decoupler ratings (3.7–10 kA fault, 45 A AC steady state, short low-inductance leads) – trade articles and manufacturer literature (worldpipelines.com, materialsperformance.com), [verify per datasheet].
- UKOPA GPG 031 DC interference (ISO 21857 replacing EN 50162) – ukopa.co.uk listing.
