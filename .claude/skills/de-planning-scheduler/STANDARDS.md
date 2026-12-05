# STANDARDS – Planning engineer (PLN)

Register of rules a German pipeline planner uses. **Always verify the current edition** (DIN Media, DVGW shop, official gazette); the contract (LV, AVB/BVB/ZVB, permits) overrides general rules. Edition column: last known; "[verify]" where not confirmed.

## 1 Contract and procurement law (time, delay, acceleration)
| No. | Title DE / EN | Governs for PLN | Key clauses / values in practice | Edition |
|---|---|---|---|---|
| VOB/A §9 (§9 EU) | Ausführungsfristen, Einzelfristen, Verzug / Execution periods | Client must set adequate periods incl. season; Einzelfristen only for essential parts | Read tender periods vs. realistic programme; §9a Vertragsstrafen, Beschleunigungsvergütung (penalty only if delay causes material disadvantage, adequate limit) | 2019 / VOB/A EU 2026 [verify] |
| VOB/A §13, §16 | Form/content of bids; exclusion | Changes to tender documents → bid excluded | Never put schedule qualifications that alter contract terms into the bid; use Bieterfragen | 2019 [verify] |
| VOB/B §5 | Ausführungsfristen / Execution periods | Start within 12 WD after call (Abs.2), adequate resources (Abs.3), default (Abs.4) | Vertragsfristen vs. non-binding plan dates; Abhilfe on request | 2016 |
| VOB/B §6 | Behinderung und Unterbrechung / Hindrance and interruption | Notice, EOT, calculation, damages, termination | Abs.1 written notice without delay; Abs.2 Nr.2 normal weather not a hindrance; Abs.3 continue; Abs.4 EOT = duration + restart + season shift; Abs.5 settlement on interruption; Abs.6 damages (lost profit only intent/gross negligence); Abs.7 > 3 months → termination | 2016 |
| VOB/B §2 Abs.5/6/8 | Vergütung bei Änderung / Price for changed and additional works | Acceleration orders, changed sequences | Price agreed before execution where possible | 2016 |
| VOB/B §4 Abs.1 | Koordination durch AG | Client coordinates other contractors/lots | Basis for hindrance from other lots | 2016 |
| VOB/B §11 | Vertragsstrafe / Penalty | Penalty per WD, cap | AGB case law: daily rate ≤ 0.2–0.3 % per WD, cap ≤ 5 % of contract sum (BGH VII ZR 210/01, 23.01.2003) [verify with LAW] | 2016 |
| BGB §642, §643 | Mitwirkung des Bestellers / Client cooperation | Compensation for client default (Annahmeverzug) | Only during default; based on price shares of idle resources (BGH VII ZR 33/19) | current |
| BGB §650b, §650c | Änderung des Vertrags; Vergütungsanpassung | Ordered changes incl. time-related (BGB Bauvertrag) | 30-day agreement period; 80 % payment rule | 2018 |
| BGB §286, §280 | Verzug / Default, damages | Contractor default, client claims | Mahnung or calendar date | current |

## 2 Case law used in delay work (verify full text with LAW)
| Decision | Point |
|---|---|
| BGH 21.03.2002 – VII ZR 224/00 | Contractor must prove time effect of each hindrance – konkrete, bauablaufbezogene Darstellung |
| BGH 24.02.2005 – VII ZR 141/03 (+ VII ZR 225/03) | Same; damages under §6 Abs.6 need concrete, sequence-based presentation; estimation (§287 ZPO) only after concrete facts |
| BGH 20.04.2017 – VII ZR 194/13 | Unusually bad weather (frost, ice, snow) is not a client cooperation duty → no §642 claim |
| BGH 26.10.2017 – VII ZR 16/17 | §642 compensation only for the period of default, not for later cost increases |
| BGH 30.01.2020 – VII ZR 33/19 | §642 amount = judge's assessment; starting point contract price shares of idle resources incl. AGK, W+G; disadvantage must exist |
| BGH 23.01.2003 – VII ZR 210/01 | Penalty cap in AGB max. 5 % of contract sum |

## 3 Planning methods and schedule quality
| No. | Title | Use | Key content | Edition |
|---|---|---|---|---|
| DIN 69900 | Projektmanagement – Netzplantechnik; Beschreibungen und Begriffe / Project network techniques | Terms (Vorgang, Anordnungsbeziehung NF/AF/EF/AE, Puffer GP/FP) | German terms for basis memo | 2009-01 (current) |
| DIN 69901-1…5 | Projektmanagement – Projektmanagementsysteme | Processes, data model, terms | Schedule as part of PM system | 2009-01 |
| ISO 21502 | Project, programme and portfolio management – Guidance on project management | General PM | | 2020 |
| ISO 21511 | Work breakdown structures | WBS rules | | 2018 |
| AACE RP 29R-03 | Forensic Schedule Analysis | 9 method implementation protocols (MIP 3.1–3.9) | method neutral | rev. 2011 [verify newer] |
| AACE RP 52R-06 | Prospective Time Impact Analysis | TIA steps | fragnet into last update | [verify edition] |
| AACE RP 49R-06 | Identifying the Critical Path | longest path, multi-calendar | | [verify] |
| AACE RP 57R-09 / 64R-11 / 41R-08 / 44R-08 | Integrated cost & schedule risk (Monte Carlo on CPM) / CPM schedule risk special considerations / range estimating / expected value | P50/P80, contingency | | [verify] |
| SCL Delay and Disruption Protocol | 2nd ed. | contemporaneous analysis, no preferred method after the event, float, concurrency | Core Principle 4 "do not wait and see" | Feb 2017 |
| DCMA 14-Point Assessment | Schedule health metrics | logic, leads 0, lags ≤ 5 %, FS ≥ 90 %, hard constraints ≤ 5 %, high float > 44 WD ≤ 5 %, negative float 0, durations > 44 WD ≤ 5 %, CPLI, BEI | thresholds are guidance [verify DCMA-EA PAM 200.1] | 2012 |
| GAO Schedule Assessment Guide | GAO-16-89G | 10 best practices (all activities, logic, durations, resources, CP, float, SRA, updating, baseline) | | 2015 |

## 4 Working time, noise, environment windows (calendar inputs)
| No. | Title | PLN use | Key values | Edition |
|---|---|---|---|---|
| ArbZG | Arbeitszeitgesetz / Working Hours Act | Shift length, Saturday, Sunday | ≤ 8 h/WD, up to 10 h if 6-month average 8 h; 11 h rest; Sunday/holiday ban §9, exceptions §§10, 13 | current |
| BRTV-Bau | Bundesrahmentarifvertrag Bau | Working time, overtime/night/Sunday surcharges | surcharges per tariff [verify current] | current |
| AVV Baulärm | Allgemeine Verwaltungsvorschrift zum Schutz gegen Baulärm | Night work limits | night 20:00–07:00 | 1970 (valid) |
| 32. BImSchV | Geräte- und Maschinenlärmschutzverordnung | Plant restrictions in residential zones | | current |
| BNatSchG §39 Abs.5, §44 | Bundesnaturschutzgesetz | Felling ban 01.03.–30.09.; species protection → windows from permit/AFB | | current |
| DIN 19639 | Bodenschutz bei Planung und Durchführung von Bauvorhaben / Soil protection during planning and execution | Soil-stop rule, trafficability, haul roads | consistency classes; table of trafficability limits [verify Tab. 3]; draft 2026 | 2019-09 |
| DIN 19731 | Bodenbeschaffenheit – Verwertung von Bodenmaterial | Handling of topsoil/subsoil, no handling of wet/frozen soil | | 2023-10 [verify] |
| DIN 18915 | Vegetationstechnik im Landschaftsbau – Bodenarbeiten | Reinstatement timing | | 2018-06 [verify] |
| BaustellV §2 | Baustellenverordnung | Vorankündigung ≥ 2 weeks before start | | current |
| GasHDrLtgV §5 | Gashochdruckleitungsverordnung | Notification of construction to authority (≥ 8 weeks before start) → predecessor of site start | [verify] | 2011 + amendments |
| StVO §45 / RSA 21 | Traffic orders, guidelines | VAO lead time 2–12 weeks → road crossing predecessors | | RSA 2021 |
| WHG §§8–10 | Wasserhaushaltsgesetz | Dewatering/test water permits → predecessors, volumes, low-flow windows | | current |

## 5 Technical standards that fix durations / hold points
| No. | Title | PLN relevance | Edition |
|---|---|---|---|
| DVGW G 463 (A) | Gashochdruckleitungen aus Stahlrohren > 16 bar – Planung und Errichtung | sequence, cover, test, documentation hold points | [verify, 2021] |
| DVGW G 469 (A) | Druckprüfverfahren Gastransport/Gasverteilung | test procedure → test durations/hold times | [verify] |
| DIN EN 1594 | Gasinfrastruktur – Rohrleitungen > 16 bar | functional requirements | [verify, 2024] |
| DVGW GW 350 | Schweißverbindungen an Rohrleitungen aus Stahl | welding/NDT sequence | [verify] |
| DVGW W 400-2 | Technische Regeln Wasserverteilungsanlagen – Bau und Prüfung | water test, disinfection durations | [verify] |
| DIN EN 805 | Wasserversorgung – Anforderungen an Systeme außerhalb von Gebäuden | water pressure test (main test hold) | 2000 |
| DVGW W 291 | Reinigung und Desinfektion von Wasserverteilungsanlagen | disinfection + bacteriological sampling (days) | [verify] |
| DIN 4124 | Baugruben und Gräben | trench widths, slopes → trench section | 2012-01 |
| DIN 18300 | VOB/C Erdarbeiten | Homogenbereiche, measurement | 2019 [verify] |

## 6 Software formats (de-facto standards)
| Format | Owner | Use |
|---|---|---|
| XER | Oracle Primavera P6 | baseline/update exchange; tables PROJECT, CALENDAR, PROJWBS, TASK, TASKPRED, ACTVCODE, TASKACTV, RSRC, TASKRSRC, UDFVALUE |
| P6 XML | Oracle | full-fidelity exchange |
| MSPDI XML | Microsoft Project | exchange with MS Project and TILOS |
| TILOS (.tpx) | Trimble (formerly Linear Project GmbH) | time-distance; P6 link |
| GAEB X83/X84 | GAEB | LV quantities as schedule inputs |

## 7 REFERENCES (accessed 2026-12-05)
- DIN 69900:2009-01 – https://www.dinmedia.de/de/norm/din-69900/113428266
- DIN 69901-1 – https://www.dinmedia.de/de/norm/din-69901-1/113428320
- DIN 19639:2019-09 – https://www.dinmedia.de/de/norm/din-19639/309596295
- AACE 29R-03 TOC – https://web.aacei.org/docs/default-source/toc/toc_29r-03.pdf
- SCL Protocol 2nd ed. commentary – https://www.fenwickelliott.com/research-insight/newsletters/international-quarterly/scl-delay-disruption-protocol-second-edition
- DCMA 14-point descriptions – https://help.deltek.com/Product/Acumen/8.11/GA/DCMA%2014%20Point%20Assessment%20Metric%20Descriptions.html ; DCMA-PAM 200.1 – https://www.dcma.mil/Portals/31/Documents/Policy/DCMA-PAM-200-1.pdf
- GAO Schedule Assessment Guide – https://gaoinnovations.gov/schedule-guide/dod-defense-contract-management-agency.html
- Oracle XER data map – https://docs.oracle.com/cd/F74771_01/English/Mapping_and_Schema/xer_import_export_data_map_project/xer_import_export_data_map_project.pdf
- Trimble TILOS – https://construction.trimble.com/en/products/tilos
- BGH VII ZR 141/03 – https://rewis.io/urteile/urteil/ne5-23-02-2005-vii-zr-14103/
- BGH VII ZR 194/13 – https://rewis.io/urteile/urteil/sdi-20-04-2017-vii-zr-19413/
- BGH VII ZR 33/19 – https://rewis.io/urteile/urteil/qei-30-01-2020-vii-zr-3319/ ; commentary https://www.roedl.com/insights/bgh-berechnung-entschaedigungsanspruch/
- AACE 57R-09 context – https://www.osti.gov/biblio/22293653
- Mechanised welding joint rates (48", for scale) – https://esab.com/ae/mea_en/about/news-folder/esab-pipeweld-orbiter-mechanized-welding-system-lowers-cost-per-joint-by-40-percent/

**Not verified online:** VOB/A EU 2026 numbering, AACE 52R-06/49R-06 editions, DCMA unit (WD vs cd) for 44-day thresholds, DVGW G 463/G 469/W 400-2 current editions, GasHDrLtgV §5 notice period, DIN 19639 Tab. 3 thresholds, overtime productivity factors, BRTV surcharges – all marked [verify].
