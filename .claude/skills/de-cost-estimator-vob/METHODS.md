# METHODS – estimating methods, formulas and worked examples

All numbers are price level 2026, EUR net, unless stated. Values are generic teaching values (anonymised), not quotes. [ANNAHME] = expert assumption; check against company payroll, RFQs and the current tariff/BGL.

## 0. Cost structure (Zuschlagskalkulation, KLR Bau)
```
EKT  = Σ_OZ ( Lohn + Stoffe + Geräte + Sonstiges + NU )            Einzelkosten der Teilleistungen
HK   = EKT + BGK                                                   Herstellkosten
SK   = HK + AGK          (AGK % on HK, or on Angebotssumme – state which)
AS   = SK + W + G        (Wagnis and Gewinn separately, % on SK or on AS)
Umlage = AS − EKT  → distributed on the cost types (EFB 221 / 223)
EP_OZ  = Σ cost type_OZ × (1 + Umlage-% of that type)
```
Kalkulation über die Endsumme (EFB 222): compute AS first, then allocate. Both must reconcile: Σ EP × Menge = AS.

## 1. Mittellohn → ASL / APSL
```
ML0   = Σ (n_i × GTL_i × (1 + premium_i)) / Σ n_i                 crew-weighted base wage (€/h)
ML    = ML0 × (1 + Σ s_j × z_j)                                   Zuschläge: overtime share × OT %, night, Erschwernis
A     = workers only; AP = incl. Polier(e)
ASL   = ML × (1 + Sozialkosten %) + Lohnnebenkosten (€/h)         Mittellohn incl. social costs and wage-related costs
APSL  = same incl. Polier
Verrechnungslohn = APSL × (1 + Umlage % on Lohn)                  EFB 221
```
Sozialkosten build-up (on productive wage): paid non-productive time (holiday via Urlaubskasse, public holidays, sickness 6 weeks, 13th month/Weihnachtsgeld per tariff) ~30-35 % · SOKA-BAU 19.8 % West (from 07/2026) · employer SV ~21-23 % (RV 9.3, KV ~8.75, AV 1.3, PV ~1.8, U1/U2/U3, Winterbeschäftigungsumlage) · BG BAU ~4-6 % · minus Urlaubskasse refund. Typical total **75-95 %**.

Lohnnebenkosten (€/h): Auslöse/lodging, Verpflegungsmehraufwand, Fahrgeld/home trips, travel time — for posted crews often 6-10 €/h.

### Worked example 1 – APSL of a DN 1000 lay-and-weld crew (12 heads)
| Role | n | GTL 04/2026 | premium | €/h |
|---|---:|---:|---:|---:|
| Vorarbeiter (LG6) | 1 | 29.72 | +15 % | 34.18 |
| Welders (LG5) | 4 | 27.29 | +27 % market | 34.66 |
| Sideboom operators (LG4 Masch.) | 2 | 26.45 | +10 % | 29.10 |
| Fitters (LG5) | 2 | 27.29 | 0 | 27.29 |
| Labourers (LG3) | 3 | 23.97 | 0 | 23.97 |
- ML0 = 357.5 / 12 = **29.79 €/h**
- Zuschläge: 22 % OT at 25 % + 3 % night at 20 % + 1.5 % Erschwernis → × 1.076 → ML = **32.06 €/h**
- Sozialkosten 81 % → 32.06 × 1.81 = 58.03 €/h
- Lohnnebenkosten: 85 % posted (lodging 38 €/night × 7/5 = 53.2 €/WD + VMA 14 €/WD + home trip 300 € every 15 WD = 20 €/WD → 87.2 €/WD ÷ 10 h = 8.72 €/h) + 15 % local Fahrgeld 2 €/h → 0.85 × 8.72 + 0.15 × 2 = **7.71 €/h**
- **APSL = 58.03 + 7.71 = 65.74 €/h**. Check: internal evidence for a lay-and-weld spread 2026: 62-67 €/h → OK. Margin: ±1 % wage = ±0.66 €/h.

## 2. Plant rates (BGL method and market)
```
A+V (%/month of mittlerer Neuwert MNW) = 100 / v + p × n / (2 × v)
   v = Vorhaltemonate over life, n = Nutzungsjahre, p = Kalkulationszins % p.a.
R   (%/month) from BGL per device group
AVR (€/month) = MNW × (A+V + R) / 100
Operating cost per working day = fuel (kW × l/kWh × engine-h) × €/l + lubricants (~10-15 % of fuel) + wear parts + operator (in Lohn)
Idle/standby: BGL reduction rules for longer idle periods (reduced A+V, R ~10 %) – check edition (BGL 2020 → BGL 2025)
```
Market long-term dry hire is often 70-95 % of BGL AVR for common machines; scarce pipeline plant (sidebooms ≥ 90 t, vacuum lifters ≥ 20 t, internal clamps, bending machines DN ≥ 1000) can be > 100 %.

### Worked example 2 – 30 t crawler excavator
- MNW 250,000 € [ANNAHME], n = 6 a, v = 60 months, p = 6.5 % → A+V = 1.667 + 0.325 = **1.99 %/month**; R = 1.6 %/month [ANNAHME, verify BGL group] → AVR = 3.59 % × 250,000 = **8,979 €/month** → ÷ 21.5 WD = 418 €/WD
- Fuel: 150 kW × 0.12 l/kWh = 18 l/engine-h × 7.2 engine-h/WD (0.72 utilisation of 10 h) = 130 l × 1.45 €/l = 188 €/WD; lubricants 12 % = 23 €/WD; teeth/wear 10 €/WD
- **Plant 639 €/WD dry + operator 10 h × APSL 60 €/h = 1,239 €/WD all-in.** Internal market evidence 2026: ~1,280 €/WD all-in; dry hire 7,600 €/month = 85 % of BGL AVR → plausible.

## 3. Crew-day rate and unit rate (EKT per OZ)
```
Aufwandswert AW (h/unit) = crew heads × hours/day ÷ output/day
Lohn/unit  = AW × APSL
Geräte/unit = Σ plant €/WD ÷ output/day
EKT/unit   = Lohn + Geräte + Stoffe(with waste %) + NU + Sonstiges
Learning curve (Wright): T_n = T_1 × n^b,  b = log2(LR); LR 0.90-0.95 for spreads; first 2-4 weeks at 60-80 % of steady output
Effective output = steady output × (1 − weather/stop-day share) × access/crossing factor
```
### Worked example 3 – EVP (lay-and-weld) unit rate, DN 1000, 18 m joints
- Crew 12 heads × 10 h = 120 h/WD; steady 40 welds/WD on dry ground [ANNAHME]; wet lowland with dewatering and peat: 22 welds/WD effective (evidence band 18-28) → 22 × 18 m = 396 m/WD
- AW = 120 / 396 = **0.303 h/m** → Lohn = 0.303 × 65.74 = 19.92 €/m
- Plant: 3 sidebooms 2,291 €/WD + 2 welding tractors 4 × 450 + clamp + generator + excavator 1,239 + vehicles 600 ≈ 11,500 €/WD → 29.04 €/m
- Consumables (electrodes 10.5 kg/weld × 7.9 €/kg + aux 46.5 €/weld) = 129.5 €/weld ÷ 18 m = 7.19 €/m; repairs at 7.5 % × (cut-out/repair 1,100 €) ÷ 18 = 4.58 €/m
- **EKT lay-and-weld ≈ 60.7 €/m** (NDT, FJC, haulage, stringing, bending are separate lines). Sensitivity: 30 welds/WD → 47.7 €/m; 18 welds/WD → 71.6 €/m.

## 4. EFB 221 – Umlage and Verrechnungslohn
### Worked example 4 – effect of where the Umlage sits
EKT: Lohn 12.0 M€ (200,000 h × ASL 60 €/h), Stoffe 2.0, Geräte 8.0, Sonstiges 0.5, NU 34.0 → 56.5 M€. BGK 15.0 → HK 71.5. AGK 8 % on HK = 5.72 → SK 77.22. W+G 5 % on SK = 3.86 → **AS 81.08 M€**; Umlage = 24.58 M€.
| Variant | Stoffe/Geräte/Sonst. | NU | Lohn (balance) | Verrechnungslohn |
|---|---:|---:|---:|---:|
| A | 35 % | 30 % | 89.2 % | 113.5 €/h (1.89 × ASL) |
| B uniform | 43.5 % | 43.5 % | 43.5 % | 86.1 €/h |
| C | 35 % | 15 % | 131.7 % | 139.0 €/h (2.32 × ASL) |
Interpretation: the AS is identical; what changes is the price of every future Nachtrag (§ 2 Abs. 5/6 pricing uses the Urkalkulation): C makes own-labour Nachträge look inflated (client challenge, § 650c "angemessene Zuschläge") and under-recovers NU-heavy Nachträge. Rule: keep Verrechnungslohn ≤ ~1.6 × ASL and NU Umlage close to the real NU management cost (15-30 %).

## 5. BGK for a linear site (time-related + one-off)
### Worked example 5 – 30 km DN 1000, 15 months execution, tail 3 months
| Block | Basis | M€ |
|---|---|---:|
| Staff (PM, 2 site managers, 4 section eng., 3 Poliere salaried, welding coord., 3 QA/QC, 3 HSE, 2 env/soil, 2+2 survey, 2 logistics, 3 QS, 2 doc control; 12-18 months each) | person-months × full cost (4.9-17 k€/month) | 4.27 |
| **Indirect wage labour** (drivers, yard, fuel, mechanics, storemen, flagmen, fence/cleaning, standby crews) | 35 % × 180,000 own direct h = 63,000 h × 55 €/h | **3.47** |
| BE one-off (mob/demob offices, pipe yards set-up, IT) | lump sums | 1.00 |
| BE time-related (offices/welfare, power/water, security) | 15 × 65 k€ | 0.98 |
| Vehicles (40 pickups/vans) | 40 × 15 × 1,300 € | 0.78 |
| Small tools, consumables | 1.5 % of Lohn | 0.18 |
| CAR/TPL insurance | ~0.45 % of contract | 0.40 |
| Bonds (Aval): performance 5 % × 1.0 %/a × 2 a; warranty 3 % × 1.0 %/a × 5 a | on 90 M€ | 0.23 |
| Stop days EV (soil moisture/breeding) not in LV | 40 d × 18 k€/d | 0.72 |
| NU mobilisation not in NU rates | — | 0.30 |
| **Σ BGK** | | **12.33 ≈ 14 % of ~88 M€** |
Plus, where not in the LV: haul-road maintenance, plates/mats beyond the LV hire period, camps, water treatment, archaeology support → realistic linear-site BGK 18-24 % of AS. The −50 % estimate omitted the indirect-labour block and carried BGK at ~12 %.

## 6. Calibration and top-down reconciliation
```
MH/m_total = (own direct + own indirect + NU hours) / route metres
Indirect ratio = own indirect / own direct (target 0.30-0.40 linear sites)
€/m_contract = Angebotssumme / route metres (state: pipe free-issue or supplied)
Gate: |bottom-up − calibrated benchmark| ≤ 10 % (MH) and ≤ 15 % (€/m); else bridge line by line
```
### Worked example 6 – calibration gate fails and is repaired
Bottom-up v0 (29.4 km DN 1000 wet lowland): own direct 150,000 h, indirect 30,000 h (20 %), NU 230,000 h → 410,000 h = **13.9 MH/m**; benchmark band 16-20, evidence 18 → −23 % → **FAIL**. €/m 1,600 vs band 2,800-3,600 → FAIL.
Repair: (1) indirect to 35 % → +22,500 h; (2) strip/trench/backfill outputs in dewatered peat sections from band median instead of dry-ground values → +36,000 own h; (3) NU scope gaps (dewatering operation, haul roads, plates, labour-only strip/backfill) → +36,000 NU h; (4) BGK rebuilt per example 5 + haul roads/plates. Result 186k + 65k + 266k = 517,000 h = **17.6 MH/m (−2 % vs evidence) → PASS**; €/m ~3,000 → inside band.

### Worked example 7 – owner-level top-down
Published owner estimate (2018): DN 1000 ≈ 2.9 M€/km (flat terrain, incl. pipe, planning) [FNB Gas workshop 2018]. Escalation 2018→08/2026 by Destatis Straßenbau index (2021 = 100; 08/2026 = 149.3; 2018 ≈ 85-88 [verify]) → × 1.70-1.76 → **4.9-5.1 M€/km**. Contractor civil+laying share with free-issue pipe typically 45-55 % of owner total [ANNAHME] → 2.2-2.8 M€/km flat terrain; terrain factor wet lowland/peat/dewatering 1.15-1.35 → **2.5-3.8 M€/km**. Bottom-up 3.0 M€/km → consistent. EHB 2022 (> 950 mm new: 2.5/2.8/3.4 M€/km, owner level) escalated ~× 1.25-1.35 gives the same order.

## 7. Escalation
```
Factor_resource = Σ_k share_k × Π (1 + step_i) for each step before period k        (wages: tariff steps)
Factor_index    = I(mid-point of consumption) / I(price base month)                  (materials, plant, diesel)
Mid-point = histogram-weighted centre of consumption, not the schedule mid-date
```
### Worked example 8 – wage escalation and Formblatt 225
(a) Price base 06/2024; hours: 45 % between 04/2025 and 03/2026, 55 % after 04/2026. Factor = 0.45 × 1.042 + 0.55 × 1.042 × 1.039 = **1.0644 (+6.4 %)**; tariff ends 31.03.2027 → for hours after 04/2027 add an assumed step 3-4 % [ANNAHME] and show ±1 % sensitivity.
(b) Formblatt 225 on sheet-pile supply: Abrechnungssumme of the listed OZ 2.0 M€; Basiswert-1 material share 400 k€; index +18 % → Mehraufwand 72 k€. Bagatellgrenze 2 % × 2.0 M€ = 40 k€ → exceeded. Selbstbehalt = max(10 % × 72 k€; 40 k€) = 40 k€ → client pays **32 k€**, contractor carries **40 k€** → price the Selbstbehalt as risk, do not escalate that material a second time.

## 8. Risk and contingency (Monte Carlo)
```
Risk register: event, cause, P, impact min/ML/max (€ and days), owner, mitigation, treatment (EP / BGK / contingency / qualification / RFI)
EV (triangular) = P × (min + ML + max)/3
Simulation: ≥ 10,000 iterations; correlate productivity drivers (weather ↔ soil stop days ↔ dewatering) ρ 0.3-0.6
Carry EV in the estimate once; contingency decision = P80 − (base + EV)
```
### Worked example 9 – contractor cost 60.0 M€ deterministic
| Driver | Model | Mean effect M€ |
|---|---|---:|
| Productivity on 55 % of cost | triangular −5 % / 0 / +25 % | +2.20 |
| Dewatering quantity | −0.5 / 0 / +2.0 M€ | +0.50 |
| Extra stop days | P 0.40 × (0.3 / 0.8 / 2.0) | +0.41 |
| Archaeology standby | P 0.25 × (0.2 / 0.5 / 1.5) | +0.18 |
| Trenchless failure/re-drill | P 0.15 × (0.5 / 1.5 / 3.0) | +0.25 |
| Weld repair above plan | P 0.30 × (0.1 / 0.4 / 1.0) | +0.15 |
20,000 iterations: **mean 63.7, P50 63.4, P80 65.8, P90 67.1 M€**. EV 3.7 M€ (6.2 %) goes into the estimate; P80 contingency +2.1 M€ beyond EV is a management decision. Note the skew: the productivity driver alone carries 60 % of the EV — the same driver that caused the −50 % estimate.

## 9. Cash flow
```
Revenue_m = Σ EP × quantity executed_m (S-curve); invoice end of month; paid after verification + 21 days (§ 16 VOB/B) → lag ≈ 1.5-2 months
Cost_m: own labour/staff same month; NU and suppliers 30 days; plant hire monthly in advance
Retention (if agreed) released at acceptance against warranty bond
Finance cost = Σ negative balance × monthly rate
```
### Worked example 10 – 90 M€ contract, 15 months, cost 82 M€ (sine S-curve)
Payment lag 2 months, 5 % retention to month 19, 40 % of cost paid same month, 60 % next month. Cumulative cash: −0.4 (m1), −4.3 (m3), −8.2 (m5), **−10.6 M€ peak (m8) = 11.8 % of contract**, breakeven m15, +8.0 M€ at m19. Finance cost at 6 %/a ≈ **0.47 M€** → in AGK or BGK. Levers: legitimate BE lump-sum OZ paid on establishment, advance payment against bond, monthly Vorhalte positions, prompt Aufmaß.

## 10. Unit-rate integrity – Mengenspekulation and its limits
Rules: (1) EP must state the true price incl. its share of Umlage (§ 13 VOB/A; Mischkalkulation → exclusion, BGH X ZB 7/04). (2) § 16d VOB/A: abnormally low total or single prices → explanation; unsupported → exclusion. (3) § 2 Abs. 3 VOB/B: over-run > 110 % → either party may demand a new price, based on actually necessary costs + reasonable surcharges (BGH VII ZR 34/18, 2019); under-run < 90 % → EP increase for uncovered fixed costs. (4) EP grossly above usual price (BGH VII ZR 201/06: > 2× and substantial amount) → agreement for the over-run void (§ 138 BGB), usual price applies.
### Worked example 11 – speculative dewatering EP
OZ "operation of dewatering set" LV 2,000 set-days; own forecast 4,000. True EP incl. Umlage 330 €/d.
- Honest: 4,000 × 330 = **1.320 M€**.
- Speculative: EP 550 €/d, other OZ reduced by 0.55 M€ to stay competitive. Up to 110 % (2,200 d) at 550 = 1.210 M€; client demands new price for the 1,800-day over-run at actual cost + surcharges ≈ 330 €/d = 0.594 M€; give-away elsewhere −0.55 M€ → **1.254 M€ < honest**, plus exclusion risk (EFB 223 shows NU cost 275 €/d vs EP 550) and § 138 risk. Conclusion: speculation rarely pays under VOB/B after 2019; document opportunities as quantity Δ only.

## 11. Variation pricing (Nachträge)
```
§ 2 Abs. 5/6 VOB/B (if contract keeps vorkalkulatorische Preisfortschreibung): new EP = reference OZ cost elements ± Δ (quantities, resources) with the Urkalkulation Umlage %
§ 650c BGB / BGH 2019 for § 2 Abs. 3: actually necessary costs (Ist-Kosten, provable) + reasonable AGK/W+G
Delay (§ 6 Abs. 6 VOB/B / § 642 BGB): time-related BGK per day × proven critical delay + unproductive plant (BGL reduced rates) + disruption loss (measured mile)
```
Always: announcement before execution (§ 2 Abs. 6), Behinderungsanzeige (§ 6 Abs. 1), contemporaneous records, Stundenlohnzettel signed daily.
