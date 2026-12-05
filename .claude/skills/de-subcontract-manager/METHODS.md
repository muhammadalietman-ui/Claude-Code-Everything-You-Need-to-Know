# SCM – Methods, formulas and worked examples

Units: € net unless stated; WD = Werktag (Mon–Sat per VOB/B practice; state if Arbeitstag Mon–Fri is meant); cd = calendar day. All legal limits: general practice, verify with LAW.

---

## 1. Back-to-back flow-down matrix (Durchstellungsmatrix)

**Purpose:** prove that every client obligation is either passed to the party that controls it or consciously kept (and priced) by us.

**Row structure (JSON `SCM_back_to_back_matrix.json`, one row per obligation):**
```
{"id":"B2B-001","group":"G05 Securities","client_clause":"<doc> §x.y (page)","client_obligation":"…",
 "client_value":"10 % performance bond, unlimited",            # number + unit
 "flow_down":"mirror 1:1 | mirror adapted | not passable | n/a",
 "nu_clause":"ZVB §… / Verhandlungsprotokoll item …","nu_value":"5 % until acceptance",
 "packages":["NU-04","NU-06"],"agb_check":"OK | individual negotiation | invalid in AGB",
 "residual_risk":{"description":"…","eur":n,"days":n,"probability":1-5,"owner":"SCM|EST|LAW"},
 "evidence":"what proves compliance on site (form, certificate, log)",
 "rfq_text_de":"…","status":"open|in RFQ|agreed|signed"}
```
**18 standard groups** (CHECKLISTS §A): G01 contract documents & order of precedence · G02 scope/interfaces · G03 consent, sub-subletting · G04 dates, milestones, windows · G05 securities · G06 payment, measurement, invoicing · G07 penalty/LDs · G08 variations & notices · G09 delay/standby/stop rules · G10 quality, ITP, hold points, documentation · G11 HSE & site rules · G12 environment, soil, archaeology, water law · G13 liability, indemnity, insurance · G14 warranty & acceptance · G15 confidentiality, data, publicity, code of conduct · G16 compliance (MiLoG/AEntG/SGB IV/tax) · G17 termination & suspension · G18 disputes, law, language.

**Rule for "mirror adapted":** the NU term may be lower than the client term only if (a) AGB law forces it, or (b) the NU cannot influence the risk. The difference is a residual risk with €.

**Residual risk € (per row):** `R = P × I` with `I` = client exposure − NU recovery; e.g. penalty gap, unlimited bond duration (aval cost of the excess years), uncapped liability (insurance deductible + uninsured share).

---

## 2. AGB limits for subcontract terms (decision table)

| Term | Safe in AGB (our standard) | Only by individual negotiation | Invalid in AGB |
|---|---|---|---|
| Penalty rate | ≤ 0.2 %/WD of net final settlement sum | 0.3 %/WD | ≥ 0.5 %/WD |
| Penalty cap | ≤ 5 % of **final net settlement sum** (unit-price: BGH VII ZR 42/22) | > 5 % | > 5 % or cap on order sum in unit-price contract |
| Interim milestone penalty | on the value of the part concerned, cumulated cap 5 % total | | separate 5 % per milestone (stacking) |
| Performance security | 5 % (up to 10 %) of net order sum, bond selbstschuldnerisch, unlimited | 10 % + retention | on first demand; bond + 10 % retention (total > ~10 %) |
| Warranty security | 3–5 %, retention replaceable by ordinary bond | > 5 % | only replaceable by bond on first demand; no replacement right |
| Warranty period | 5 years (+ buffer months to align with client) | longer for special parts | acceptance deferred indefinitely |
| Payment term | ≤ 30 days from receipt of verifiable invoice (§308 Nr. 1a) | ≤ 60 days, express & justified (§271a) | pay-when-paid; review period + 30 days |
| Retention per Abschlag | ≤ 10 % per payment until security amount reached (§17(6)) | | permanent 10 % + bond |
| Change orders | VOB/B §1(3)(4) unchanged | broader instruction rights | unilateral price setting by AG |
| Liability | statutory | caps in favour of NU | exclusion of NU's §650f right |

---

## 3. Securities – method

**Stack check during execution:** `S_exec = s_perf + s_ret,exec` (as % of order). Target ≤ 10 %; ≥ 10 % plus other burdens → LAW review.
**Warranty security:** `S_warr = s_w × final net sum`; release date `= start + agreed period` (state it – VOB/B §17(8) Nr. 2 default is 2 years).
**Escrow rule:** a private main contractor must pay cash retention into a joint escrow account (Sperrkonto) within 18 WD (VOB/B §17(6) Nr. 1) → **no liquidity gain**; most NUs replace by bond anyway.
**Aval cost:** `C_aval = A × r × t` with A = bond amount, r = 0.5–2.0 % p.a. (bank) or 0.4–1.5 % p.a. (surety insurer), t = years. NU prices this into the rates (≈ 0.1–0.4 % of order value for 5 % performance + 5 % warranty).
**§650f BGB (NU demands security from us):** `A_650f = (agreed price + ordered variations − payments made) × 1.10`; NU reimburses our cost up to 2 % p.a.; if we do not provide in reasonable time (practice 7–14 cd) → NU may stop work or terminate.

---

## 4. Payment terms and cash flow mirroring

Client: invoice cut-off T0, client pays at `T0 + d_C` (e.g. 21–30 d after receipt). NU: pays at `T0 + d_N`.
**Cash neutrality target:** `d_N ≥ d_C − 3 d` (time for our own check). Never later than 30 d (AGB).
**Retention mismatch:** client retention `r_C` on our invoice vs NU retention `r_N`; cash gap per month `= Σ NU billing × (r_C − r_N)` if `r_C > r_N`. Peak cash need = cumulative.
**Durchgriffsfälligkeit (§641 Abs. 2 BGB, BGB contracts only):** NU payment due once the client has paid for the NU's work – watch it when VOB/B is not agreed.

---

## 5. Progress-payment check (Abschlagsrechnungsprüfung)

```
G_cum   = Σ_OZ (q_cum,OZ × EP_OZ) + Σ approved variations_cum + Σ daywork_cum (signed sheets)
          [+ 0.8 × offer × % complete for disputed §650b/c variations – only if §650b procedure met]
R_cum   = retention rate × G_cum (until security amount reached / or bond in place → 0)
B_due   = back-charges due and notified (deadline expired, cost documented)
P_prev  = Σ payments before
Due     = G_cum − R_cum − B_due − P_prev − penalties reserved (only if agreed to be deducted)
Tax     = if no valid §48b certificate at payment date: withhold 15 % × amount paid (§48 EStG)
VAT     = 0 under §13b (construction service, our USt 1 TG) else 19 %
```
Checks (in order): invoice formal (§14 UStG, §13b note), cut-off date, quantities vs. joint measurement/client confirmation (q_NU ≤ q_client for the same OZ), unit prices vs. contract, variation status, daywork sheets signed within 6 WD, retention/bond status, back-charges, §48b online check printout, social/compliance documents of the month, approval (site manager + SCM). **Cycle time target ≤ 10 WD**, payment ≤ 21 d (VOB/B §16(1)).

---

## 6. Variations (Nachträge) – NU side

1. Classify: §2(3) quantity / §2(5) changed / §2(6) additional / §2(8) unordered / §2(9) extra drawings / §6 delay cost / §650b/c (BGB).
2. Mirror check: is there a client variation? Link NU-N-xx ↔ client N-xx; client price must cover NU price + own share + surcharges.
3. Price from **Urkalkulation** (sealed at award; open only jointly): `EP_new = EKT_new × (1 + z_BGK + z_AGK + z_WG)` with the NU's original surcharge rates; §650c alternative: actual necessary costs + reasonable surcharges.
4. Time: separate time claim (§6) – never mixed into price without explicit time statement ("inkl./exkl. Bauzeitauswirkung").
5. Decide within 10 WD (or 30 d window §650b); log: received, checked, offered, agreed, invoiced.

**§2(3) quantity re-pricing:**
- Overrun > 110 %: new price for quantity above 110 %: `EP' = EP − f_fix` (fixed costs already recovered) ± changed cost.
- Underrun < 90 %: `EP' = EP + (q_LV − q_act) × f_fix / q_act` (fixed-cost recovery; whether the full shortfall or only below 90 % counts is debated [verify]) – unless compensated by other items.

---

## 7. Delay (Behinderung, VOB/B §6)

- Notice: written, without delay (≤ 1–2 WD), content: cause, affected activities, expected effect, reservation of claims.
- Extension: `Δt = d_hindrance × (critical share) + t_restart + t_season` (§6(4)).
- Standby cost (NU claim): `C = Σ (plant rate × standby factor × days) + Σ (idle crew h × rate)` – mirror the client's standby formula exactly.
- Concurrency: NU-caused and client-caused delays overlap → time yes, money no (common practice [verify]).
- Pass-down: client-caused delay → our §6 notice to client the same day; NU-caused → default notice (Mahnung) with deadline, then penalty/damages.

---

## 8. Defects and back-charges (Gegenforderungen)

Sequence: (1) written notice with defect description, photos, location (km/weld no.), deadline (reasonable: 3–10 WD, emergencies 24 h); (2) after expiry: second deadline with termination/substitution warning if §4(7); (3) Ersatzvornahme (substitution) with own/third-party resources, documented hours, plant, material; (4) back-charge invoice with cost evidence; (5) set-off only against due NU claims.
`BC = Σ labour h × rate + Σ plant h × rate + material + third-party invoices + documented overhead (actual, or agreed flat % if individually agreed)`.
Typical back-charge sources: road cleaning, damage to third-party utilities, fence/plates loss, rework of coating, soil-protection breaches (client fines), HSE violations (only if agreed as contract penalty – separate cap), waste mis-classification.

---

## 9. Contractor-liability exposure (Auftraggeberhaftung)

`Exposure/month ≈ h_month × [ w_min,net + w_gross × s_SV + w_gross × s_SOKA + BG ]`
with h_month = NU staff × hours; s_SV ≈ 40 % total social insurance (employer + employee share) [verify current rates]; s_SOKA ≈ 15 % (West, verify). Controls: monthly NU declaration, payroll sample (2–5 employees), UBB (tax, health insurer, BG BAU), SOKA certificate, PQ. Security sizing: performance security should cover ≥ 1 month of exposure for labour-heavy NUs.

---

## 10. Subcontract KPIs (monthly per package)

| KPI | Formula | Green / amber / red |
|---|---|---|
| Output vs. plan | actual qty / planned qty (period) | ≥ 95 % / 85–95 % / < 85 % |
| SPI (package) | earned value / planned value | ≥ 0.95 / 0.85–0.95 / < 0.85 |
| Variation ratio | Σ claimed variations / order value | < 5 % / 5–15 % / > 15 % |
| Variation acceptance | agreed / claimed (value) | tracking (typ. 40–70 %) |
| Variation cover | client-agreed mirror / NU agreed | ≥ 100 % / 90–100 % / < 90 % |
| Payment cycle | invoice receipt → payment | ≤ 21 d / 22–30 d / > 30 d |
| Open defects | count & age > deadline | 0 / 1–5 / > 5 |
| Weld repair rate (if welding NU) | repairs / welds tested | < 3 % / 3–5 % / > 5 % (DN 1000 gas in wet peat: ~7–8 % observed) |
| LTIF / incidents | LTI × 10⁶ / h | 0 / < 2 / ≥ 2 |
| Compliance | documents complete (%) | 100 % / 95–99 % / < 95 % → payment block |
| Documentation | as-built/QA records delivered on time | ≥ 95 % / 85–95 % / < 85 % |
| Back-charge recovery | recovered / raised | ≥ 80 % / 50–80 % / < 50 % |

## 11. Dispute escalation ladder
L1 site level (site manager ↔ NU foreman), 5 WD → L2 project level (PM/SCM ↔ NU PM), 10 WD, written position papers → L3 management (MD level), 15 WD → L4 mediation/adjudication (SL Bau / SOBau) or Schiedsgutachten for quantities/defects (§317 BGB), 4–8 weeks → L5 arbitration (DIS/SL Bau) or court (Baukammer LG), 12–36 months. Rules: works continue (VOB/B §18(5)); evidence preservation (§485 ZPO) for defects before backfill; never stop paying undisputed amounts.

## 12. Close-out sequence
Completion notice → joint inspection → acceptance protocol (defects list, **penalty reservation**, documentation status, start of warranty) → final measurement (follow client final measurement) → NU final invoice (§14(3) period) → check ≤ 30 d → final payment letter with written notice of exclusion effect (§16(3) Nr. 2) → swap performance bond for warranty security → reminder calendar for warranty inspections (e.g. at 4 years 6 months) → release of warranty security at period end when no open claims → archive (compliance, as-built, test records, ≥ 10 years for tax).

---

## 13. Worked examples

### WE-1 Penalty cap and penalty gap (gas line, earthworks NU)
Inputs: NU earthworks order €4.00 m (unit price), forecast final settlement €3.60 m; NU penalty 0.2 %/WD, cap 5 % of final net settlement sum. Client penalty 0.2 %/WD on €95 m, cap 5 %. NU causes 15 WD critical delay.
- NU penalty/WD = 0.002 × 3.60 m = **€7,200/WD**; cap = 0.05 × 3.60 m = **€180,000**, reached after 180,000/7,200 = **25 WD**.
- Client penalty/WD = 0.002 × 95 m = **€190,000/WD**; 15 WD → **€2.85 m**.
- NU penalty 15 × 7,200 = **€108,000** → gap **€2.742 m**.
Result: the gap is recoverable only as delay damages (§6(6) VOB/B, fault required; penalty paid by us counts as damage if NU was warned of its level) and limited by NU solvency. Margin: plan ≥ 10 WD float between NU milestone and client milestone; disclose client penalty level in the RFQ; Wagnis for the rest (e.g. P = 10 % × €2.7 m = €0.27 m).

### WE-2 Security stack check (water main, dewatering NU)
Order €2.50 m. Draft ZVB: 5 % performance bond + 10 % retention of each Abschlag until acceptance + 5 % warranty retention.
- Execution burden = 5 % + 10 % = **15 %** (€375,000) → fails total-burden test (BGH VII ZR 29/13) → risk that the bond clause is void.
- Fix: performance bond 5 % (€125,000), no retention during execution; warranty security 3 % of final sum (€75,000 at €2.5 m) as retention replaceable by ordinary bond, period 5 years 6 months. Execution burden **5 %** ✓, warranty **3 %** ✓ (client side 5 % – residual 2 % × €2.5 m = €50,000 uncovered warranty security, low risk).

### WE-3 Progress payment evaluation with expired §48b certificate
Cumulative: OZ A trench 12,400 m × €38.50 = €477,400; OZ B soil exchange 3,150 m³ × €12.80 = €40,320; OZ C pump wells 18 St × €2,450 = €44,100; approved variation N-01 €26,500. Retention 5 % (no bond). Previous payments €410,000. Back-charge road cleaning €3,800 (deadline expired, notified). NU claims disputed N-02 offer €40,000, 60 % executed, §650b procedure not followed → not payable at 80 %.
- G_cum = 477,400 + 40,320 + 44,100 + 26,500 = **€588,320**
- R_cum = 5 % × 588,320 = **€29,416**
- Due = 588,320 − 29,416 − 3,800 − 410,000 = **€145,104** (no VAT, §13b)
- §48b certificate expired at payment date → withhold 15 % × 145,104 = **€21,766** (paid to NU's tax office, declared by the 10th of the following month); NU receives **€123,338**.
Margin: if NU follows §650b (offer + 30 d), 80 % × 40,000 × 60 % = €19,200 would become payable next month – budget it.

### WE-4 Quantity re-pricing VOB/B §2(3) and mirror to client
LV trench excavation 20,000 m³ at EP €9.00; Urkalkulation: EKT €6.80, fixed share (BGK + AGK) €1.70, W+G €0.50.
- Overrun: actual 26,000 m³. 110 % = 22,000 m³ at €9.00 = €198,000; above 4,000 m³ at EP' = 9.00 − 1.70 = **€7.30** = €29,200. Total **€227,200** vs. €234,000 at old price → saving **€6,800** (NU may claim higher if costs rose).
- Underrun: actual 15,000 m³ (75 %). Fixed share lost = 5,000 × 1.70 = €8,500 → EP' = 9.00 + 8,500/15,000 = **€9.567** (full-shortfall method [verify]).
- Mirror: the same OZ on the client side gives our own §2(3) claim/credit; the NU price change must be ≤ our client price change, else flag to EST.

### WE-5 Delay extension and standby mirrored to client formula (§6)
Client-caused permit delay stops a dewatering section 12 WD. Restart 2 WD; shift into December adds 3 WD (§6(4) season).
- Extension = 12 + 2 + 3 = **17 WD**.
- Client standby formula: plant at 80 % of rate for 8 h/day, no weekends; labour if not redeployable.
- NU plant €2,400/day (100 %) → standby 0.8 × 2,400 = €1,920/day; idle crew 4 × 8 h × €58 = €1,856/day.
- Mirrored NU payment = 12 × (1,920 + 1,856) = **€45,312**; NU full-rate claim 12 × (2,400 + 1,856) = €51,072 → difference **€5,760** rejected by contract (same formula). Margin: 0 because mirrored.

### WE-6 §650f security demanded by a trenchless NU
Order €3.20 m + ordered variations €0.40 m − payments €1.50 m = €2.10 m; × 1.10 = **€2.31 m** security. Aval at 1.2 % p.a. for 10 months = 2.31 m × 0.012 × 10/12 = **€23,100**, reimbursable by NU (≤ 2 % p.a. cap: 2.31 m × 0.02 × 10/12 = €38,500 ✓). Action: request aval line headroom ≥ largest likely §650f demand (here €2.3 m) at award; reply within 7–14 cd.

### WE-7 Warranty security cost and duration alignment
NU coating package, final €1.80 m; NU acceptance 15.10.2026; client acceptance 30.04.2027; client warranty 5 years from client acceptance → ends 30.04.2032.
- NU clause "5 years from client acceptance, at the latest 5 years 6 months after NU acceptance": 30.04.2032 vs. 15.04.2032 → NU ends **15.04.2032**, gap **15 days** → use 5 years 7 months cap (ends 15.05.2032) ✓.
- Warranty security 5 % = €90,000; NU bond cost 1.0 % p.a. × 5.6 years ≈ **€5,040** (0.28 % of order, priced by NU).
- Our own warranty bond to client 5 % × €100 m = €5 m × 1.0 % × 5 = **€250,000** aval cost (EST: BGK/AGK).

### WE-8 Back-charge after Ersatzvornahme
NU fails to remove spoil from public road after 2 WD deadline. Own resources: excavator 2 d × €1,150 = €2,300; truck 2 × 8 h × €78 = €1,248; labour 2 × 2 × 8 h × €52 = €1,664; disposal 120 t × €18 = €2,160. Sub-total €7,372; documented site overhead 8 % = €590 → **€7,962**. Plus client fine for road soiling (if any) passed as damage. Set-off in next payment because claim is due and notified.

### WE-9 Contractor-liability exposure of a labour-heavy NU
45 workers × 190 h = 8,550 h/month; minimum wage 2027 €14.60 (net ≈ 75 % → €10.95); actual gross €22/h; s_SV 40 %, s_SOKA 15 % [verify rates].
- Net wage guarantee ≈ 8,550 × 10.95 = €93,623; SV ≈ 8,550 × 22 × 0.40 = €75,240; SOKA ≈ 8,550 × 22 × 0.15 = €28,215 → **≈ €197,000/month**.
- Undetected for 3 months → **≈ €0.59 m**. NU order €3.0 m with 5 % bond = €150,000 covers < 1 month → add monthly checks + right to withhold and pay directly (VOB/B §16(6)) + compliance clerk in BGK.

### WE-10 Award date back-calculation (long-lead trenchless NU)
ROS 15.09.2025; mobilisation 2 wk; lead time (design, rig, pipe string prep) 16 wk; client consent 3 wk; negotiation + contract 3 wk.
- Contract signature = 15.09.2025 − 14 d − 112 d = **12.05.2025**; consent request ≤ **21.04.2025**; negotiation start ≤ **31.03.2025**.
If client contract award is 31.03.2025 → zero float → LOI with cost cap and capacity reservation at tender stage, second bidder kept warm.

### WE-11 Final account and exclusion effect
NU final invoice received 03.11.2026; check ≤ 30 d → final payment 01.12.2026 with written notice of exclusion effect. NU must reserve by **29.12.2026** (28 d) and substantiate by **26.01.2027** (+28 d). Missing reservation → further claims excluded (VOB/B §16(3) Nr. 2–5; valid only where VOB/B is agreed as a whole [verify]).
