# METHODS – working methods of the construction & procurement lawyer (LAW)

All methods produce **preparatory assessments**. Legal values and decisions: see `STANDARDS.md`; market numbers: `PRODUCTION_RATES.md`. Mark assumptions **[ANNAHME]**, unverified law **[verify]**.

---

## 1. Client and procedure classification (step 2 of the work procedure)

```
Client is a public body / body governed by public law (§ 99 GWB)?   → public client
 └ performs a sector activity (water, gas, electricity, heat, transport)? → also sector client; for sector contracts SektVO applies (§ 100(1) Nr. 1)
Private undertaking with special/exclusive rights or dominated by public clients, sector activity (§ 100(1) Nr. 2)? → sector client (e.g. gas TSO, regional water company)
None of the above → private client: no procurement law, only BGB/AGB law and the client's own rules
Estimated value ≥ EU threshold (works EUR 5.404 m net from 01.01.2026 [verify]) → GWB Part 4 + VgV/VOB/A EU or SektVO; below → budget law / UVgO / VOB/A Abschn. 1 (public) or nothing (sector private)
```
Output row: `client_type | legal basis | threshold test (value, source) | procedure | applicable law version (procedure start date vs 01.07.2026) | competent Vergabekammer (Bund/Land) | review route open? (yes/no)`.

**Why it matters**: Rüge/review only exists above threshold for public and sector clients. A private client's "tender" is a contract negotiation – no exclusion law, but the client can simply disregard non-compliant offers.

## 2. Clause-review matrix (Klauselmatrix) – core method

### 2.1 Columns (`LAW_clause_matrix.json`, one object per clause)
| Field | Content |
|---|---|
| `id` | LAW-K-001 … |
| `source` | document + clause no. (contract, AVB, BVB, ZVB, LV preamble OZ, form) |
| `topic` | one of: basis/precedence, price/escalation, quantities, variations, time/EoT, penalty, delay damages, liability/cap, indemnity, insurance, securities, payment/retention, set-off/assignment, acceptance, warranty/limitation, ground/UXO/archaeology, permits, design responsibility, subcontracting, termination/suspension, compliance/LkSG, IP/confidentiality, law/venue/disputes |
| `clause_summary` | ≤ 40 words, client wording in German quotes where decisive |
| `benchmark` | the VOB/B or BGB default it replaces (e.g. "§ 17(8) Nr. 2 VOB/B: warranty security returned after 2 years") |
| `deviation` | what is worse/better for the contractor |
| `agb_status` | AGB (client-drafted, multiple use) / individual (negotiated, documented) / unclear |
| `agb_test` | § 305c surprising? § 307(1) S. 2 transparency? § 307(2) deviation from essential principle? § 309 list (indirect B2B)? case reference or "[verify]" |
| `validity` | `wirksam` / `zweifelhaft` / `voraussichtlich unwirksam` + consequence (§ 306 statutory law applies) |
| `probability_P` | probability the risk event occurs in this project (0–1) |
| `impact_I_eur` | EUR impact if it occurs and the clause is enforced |
| `enforce_factor` | 1.0 wirksam / 0.5–0.75 zweifelhaft / 0.25–0.5 voraussichtlich unwirksam |
| `ev_eur` | P × I × enforce_factor |
| `priority` | Must / High / Medium / Accept (rules §2.3) |
| `treatment` | accept · price (EV to EST) · bidder question · Nebenangebot · negotiation proposal · Rüge (lawyer decision) · back-to-back |
| `target_wording_de` / `fallback_de` | mark-up text |
| `flow_down` | how it goes into subcontracts |
| `links` | risk IDs, RFI IDs, clash IDs, LV OZ |

### 2.2 Procedure
1. Read the contract top-down; list the **order of precedence**; flag missing documents (a missing contract = worst-case assumption on all topics).
2. For each topic of the list in 2.1 find **all** clauses (contract, AVB, LV preambles, technical specs often hide risk clauses: "Baugrundrisiko trägt der AN", "Erschwernisse sind einzurechnen").
3. Compare with the benchmark; if identical to VOB/B → one row "accept" for the block.
4. AGB test (§2.4). Never rely on invalidity in the price – use `enforce_factor`.
5. Quantify P and I with EST/PLN/engineers; compute EV.
6. Assign priority and treatment; write target and fallback wording (German).
7. Aggregate: total EV by topic → `LAW_cost_inputs.json`; Must items → negotiation list; questions → `LAW_rfi_proposals.json`.

### 2.3 Priority rule
- **Must**: uncapped or existential exposure (liability, delay damages without cap, securities > 15 % or first demand, unlimited warranty restart, ground risk fully shifted), or EV ≥ 0.5 % of V.
- **High**: EV 0.1–0.5 % of V, or deadline-driven loss of rights (claim time bars, notice as condition precedent).
- **Medium**: EV < 0.1 % of V but recurring administrative burden or relationship risk.
- **Accept**: equal to VOB/B/BGB or market-standard.

### 2.4 AGB test sequence
1. Is it AGB? Client-provided tender terms are AGB unless genuinely negotiated (§ 305(1) S. 3; mere acceptance after discussion ≠ negotiated). Tender rules forbidding changes → always AGB.
2. Incorporated? (§ 305(2) not needed B2B; reference + reasonable access suffices.)
3. Surprising (§ 305c(1))? Hidden in technical spec or LV preamble, unusual content → not part of contract.
4. Ambiguous (§ 305c(2))? Interpretation **against the client** – write down the contractor-friendly reading.
5. Content control: § 307(2) Nr. 1 (deviation from statutory model: e.g. § 642, § 645, § 650c, § 650f, § 640, § 634a), Nr. 2 (endangers contract purpose), § 307(1) S. 2 transparency; § 309 items as indicators in B2B (Nr. 7 liability exclusion of own gross fault, Nr. 12 burden of proof, Nr. 5 lump-sum damages, Nr. 6 penalty).
6. Consequence: void clause → statutory law (§ 306); no reduction to a valid core. If the **client** is the user, invalidity helps us; for our own subcontract templates the same rules hit us.
7. VOB/B privilege check: agreed "als Ganzes" without content change? Else each VOB/B clause is tested individually (§ 13(4) 4-year period vs 5 years BGB, § 16(3) Nr. 2 final-payment defence, § 2(8) void when client uses it against contractor? – lawyer to confirm).

## 3. Exclusion-risk test for bid documents
Test each sentence of cover letter, annexes, technical proposal, price sheets, alternative offers:
| Question | If yes |
|---|---|
| Does it change, limit, add a condition to or reinterpret a requirement of the tender documents (scope, quantity, time, price basis, contract term, form)? | Change of tender documents → exclusion risk (VgV § 53(7)/§ 57(1) Nr. 4; VOB/A EU § 13/§ 16 [verify 2026 no.]; SektVO by equal treatment [verify]). Delete or convert (see §4). |
| Does it state that an item is "not included", "excluded", "by others", "subject to"? | Same. Turn into question or priced assumption consistent with the documents. |
| Is a requested declaration, evidence, price or form missing/incomplete? | Request for missing documents is discretionary (VgV § 56, SektVO § 51 [verify]); prices for essential items generally **cannot** be supplemented → complete before submission. |
| Is a price obviously speculative (e.g. EUR 0.01 or 10× market) or shifted between items (Mischkalkulation)? | Exclusion for incomplete price declaration (shifting) or abnormally low offer review; flag to EST. |
| Is the bidder identity/ARGE composition different from the prequalified/invited entity? | Identity change → exclusion unless consented. |
| Is an alternative (Nebenangebot) offered where variants are not admitted, or without minimum requirements met? | Variant not assessed; main offer must stand alone. |

## 4. Qualification / clarification drafting pattern (DE + EN)

### 4.1 Hierarchy (use the first route that works)
1. **Bieterfrage** before the question deadline – neutral, factual, ends with a question; no "we assume".
2. **Interpretive note without limitation** (only if the note reads the documents the way any bidder must read them, e.g. preamble + LV item combined): "Erläuterung – keine Einschränkung des Angebots".
3. **Nebenangebot** (only if admitted): carries the commercial deviation, priced, complete, labelled.
4. **Negotiation proposal** (negotiated procedure, initial offer, documents invite it – e.g. AVB clause "objections in separate annex"): separate annex, expressly not a condition of the main offer.
5. **Price the risk** (cost input) – always possible, never visible as a condition.
6. **Rüge** (lawyer decision) – if the requirement is unlawful and a question did not cure it.

### 4.2 Templates
**(a) Bidder question – risk not described**
- DE: "Die Leistungsbeschreibung enthält zu [Kampfmittelfreiheit / Grundwasserständen / archäologischen Verdachtsflächen] im Bereich [Abschnitt/Stationierung] keine Angaben (vgl. DIN 18299 Abschnitt 0). Bitte teilen Sie mit, ob hierzu Untersuchungsergebnisse vorliegen, und stellen Sie diese zur Verfügung. Bitte bestätigen Sie ferner, nach welchen Positionen des LV Mehraufwendungen vergütet werden, falls Verhältnisse angetroffen werden, die von den Angaben der Vergabeunterlagen abweichen."
- EN: "The specification contains no information on [UXO clearance / groundwater levels / archaeological suspect areas] in [section/chainage] (cf. DIN 18299 section 0). Please state whether investigation results exist and provide them. Please also confirm under which LV items additional costs are remunerated if conditions deviate from the tender information."

**(b) Bidder question – unclear contract clause**
- DE: "Ziff. [x] der [AVB] sieht [Inhalt] vor; Ziff. [y] / LV-Pos. [OZ] regelt [abweichender Inhalt]. Bitte bestätigen Sie, welche Regelung gilt und in welcher Rangfolge die Vertragsbestandteile stehen."
- EN: "Clause [x] of the [general terms] provides [content]; clause [y] / LV item [OZ] provides [different content]. Please confirm which provision applies and the order of precedence of the contract documents."

**(c) Bidder question – excessive requirement (pre-Rüge)**
- DE: "Die Anforderung [z. B. Referenz Rohrvortrieb ≥ DN 2000] steht nach unserem Verständnis nicht in Verbindung mit dem Auftragsgegenstand, da [Begründung]. Bitte prüfen Sie, ob gleichwertige Referenzen [z. B. HDD/Direct Pipe ≥ DN 1000] als Nachweis anerkannt werden."
- EN: "In our understanding the requirement [e.g. pipe-jacking reference ≥ DN 2000] is not linked to the subject matter because [reason]. Please confirm whether equivalent references [e.g. HDD/Direct Pipe ≥ DN 1000] will be accepted."

**(d) Cover letter – unconditional offer + separate annexes**
- DE: "Wir bieten die ausgeschriebenen Leistungen auf Grundlage der Vergabeunterlagen einschließlich aller Bieterinformationen bis [Datum] uneingeschränkt an. Die beigefügte Anlage [B] 'Erläuterungen zur Kalkulation' und Anlage [C] 'Vorschläge für die Vertragsverhandlung' sind keine Bedingungen, Einschränkungen oder Änderungen unseres Angebots; im Fall eines Widerspruchs gehen die Vergabeunterlagen vor."
- EN: "We offer the works as tendered on the basis of the tender documents including all bidder information up to [date] without restriction. Annex [B] 'Notes on the calculation' and Annex [C] 'Proposals for contract negotiation' are not conditions, limitations or changes of our offer; in case of conflict the tender documents prevail."

**(e) Negotiation proposal (annex C row)**
- DE: "Ziff. [x] [Thema] – Vorschlag: [Zielformulierung]. Begründung: [Marktüblichkeit / Versicherbarkeit / Rechtsprechung]. Auswirkung bei Annahme: Preisreduzierung um EUR [ ] bzw. [ ] % (gesonderter Hinweis, nicht Bestandteil der Wertung)."
- EN: "Clause [x] [topic] – proposal: [target wording]. Reason: [market standard / insurability / case law]. Effect if accepted: price reduction of EUR [ ] / [ ] % (separate note, not part of evaluation)."

**(f) Calculation note that is safe**
- DE: "Für Pos. [OZ] haben wir die Kolonne gemäß Vorbemerkung [ ] wie folgt definiert: [Personal/Geräte]. Die Definition dient der Abrechnung der Stillstandspositionen und ändert die Leistung nicht."
- EN: "For item [OZ] we defined the crew per preamble [ ] as: [staff/plant]. The definition serves the billing of standby items and does not change the scope."

### 4.3 Rüge structure (lawyer signs/approves)
Addressee per notice → "Rüge gemäß § 160 Abs. 3 GWB" → facts (document, page, date recognised) → violated rule (e.g. § 122(4) GWB link to subject matter; § 97(2) equal treatment; § 121 GWB exhaustive description; § 31 SektVO/VgV technical spec [verify]) → requested remedy with deadline (short, e.g. 3 working days given the bid deadline) → reservation of review application. EN summary for management only.

### 4.4 Forbidden-words check (cover letter, annexes, technical proposal, price sheets)
`vorbehaltlich · unter der Bedingung · unter Vorbehalt · wir behalten uns vor · gilt nur, sofern · setzt voraus, dass · nicht enthalten · nicht im Preis · bauseits (if not in the documents) · ausgenommen · abweichend von · wir gehen davon aus, dass … (followed by a scope-changing assumption) · subject to · excluded · not included · assuming that · provided that`.
Each hit → delete, move to question, or rewrite as interpretive note consistent with the documents.

## 5. Deadline arithmetic
- BGB §§ 187–193: event day not counted; ends at 24:00 of the last day; if last day is Sat/Sun/holiday at place of performance → next working day (§ 193 – applies to declarations, debated for GWB deadlines → **never use the extension, calculate conservatively**).
- **Werktage** (VOB/B §§ 11, 12, 14, 15, 17) = Monday–Saturday; **Arbeitstage** = Monday–Friday (if defined); **Kalendertage** (GWB) = all days.
- Contract time bars (e.g. "notice within 3 days", "offer within 20 days") → register with start event, deadline, owner, evidence of dispatch (email + registered letter/portal log).

## 6. Pricing methods for changes, delay and compensation

### 6.1 Variation price (VOB/B § 2(3)/(5)/(6), BGB § 650c)
- Agreed method in contract? → apply it.
- Else **actual necessary costs** (Ist-Kosten, verified by invoices, timesheets, BGL for own plant) **+ reasonable surcharges** (BGK if additional, AGK, W&G) – BGH VII ZR 34/18 (for § 2(3)); OLGs extend to § 2(5)/(6); § 650c BGB codifies it with the deposited Urkalkulation presumed correct (§ 650c(2)).
- Keep both calculations: **(A) Urkalkulation update** (vorkalkulatorische Preisfortschreibung) and **(B) actual costs + surcharges**; use the contractually valid one; if both valid (§ 650c(2) option), choose the more favourable and be consistent.

### 6.2 Delay: three bases, never mix in one item
| Basis | Requires | Measures | Includes profit? |
|---|---|---|---|
| § 2(5) VOB/B / § 650c BGB (ordered change of time/sequence) | client order (express or implied, e.g. resequencing instruction) | changed costs | yes (surcharges) |
| § 6(6) VOB/B (damages) | hindrance, written notice or obviousness, client fault, causation shown bauablaufbezogen | actual loss (difference) | lost profit only intent/gross negligence |
| § 642 BGB (compensation) | client's failure to cooperate (e.g. site not available, permits, free-issue material late), offer of performance, default of acceptance | agreed remuneration share of idle resources for the default period incl. AGK, W&G; minus saved costs | W&G share yes (BGH VII ZR 33/19); only default period (VII ZR 16/17) |
Time: § 6(2), (4) VOB/B – EoT = hindrance duration + restart allowance + shift into unfavourable season.

### 6.3 Expected-value pricing of legal risks
`EV = P × I × enforce_factor`; for caps: `EV = Σ_events P_i × min(I_i, cap) – insurance recovery + deductibles`. Escalation: `E = Σ_cost_type (share × index rate p.a. × time from price base to cost mid-point)`.

---

## 7. Worked examples (DN 600–2400 pipelines; numbers illustrative, [ANNAHME] where market inputs)

### WE-1 Rüge deadline (sector client, negotiated procedure)
Bid deadline Fri 12.03.2027 12:00. On Tue 02.03.2027 the team recognises that eligibility requires a pipe-jacking reference ≥ DN 2000 although the scope contains only open-cut DN 1200 and one HDD.
- § 160(3) Nr. 1: 10 calendar days → 03.03.–12.03.2027, ends 12.03.2027 24:00.
- § 160(3) Nr. 3: recognisable from documents → **by bid deadline 12.03.2027 12:00** → binding limit is the earlier one.
- Practice: bidder question (template 4.2 c) by 04.03.; if not answered by 08.03. → Rüge sent 09.03. with remedy deadline 11.03.
- Client refuses on Mon 15.03.2027 → review application latest **30.03.2027** (15 calendar days, § 160(3) Nr. 4); award ban starts only once VK notifies the client (§ 169).
**Result**: send Rüge ≥ 3 days before bid deadline; margin 3 days.

### WE-2 Quantity increase > 110 % (§ 2(3) Nr. 2 VOB/B, BGH 2019)
Sheet piling for a deepened DN 1000 crossing bundle: LV 4,000 m² at EP EUR 95.00 (Urkalkulation: direct 72.00, BGK share 10.00 [rig mobilisation spread over quantity], AGK 8.00, W&G 5.00). Final quantity 5,200 m² (130 %).
- 110 % = 4,400 m² × 95.00 = **EUR 418,000** at contract price.
- Excess 800 m²: actual necessary direct cost (deeper embedment, verified invoices) EUR 81.00/m²; no extra mobilisation → BGK 0; surcharges AGK 9 % and W&G 5 % on cost: 81.00 × 1.09 × 1.05 = **EUR 92.70/m²** → 800 × 92.70 = EUR 74,160.
- Total 492,160 vs. 5,200 × 95.00 = 494,000 → new price is **EUR 1,840 lower**: the fixed BGK share is not paid again on the excess.
**Lesson**: claim § 2(3) only where actual unit costs rise (here: break-even direct cost = 95.00/1.1445 = 83.01 EUR/m²); expect the client to request a new price on items with front-loaded BGK. Margin: actual cost 2.4 % below break-even → do not request.

### WE-3 Quantity reduction < 90 % (§ 2(3) Nr. 3 VOB/B)
Closed dewatering (wellpoints) LV 20,000 m at EP 38.00 incl. treatment-plant set-up EUR 120,000 spread as 6.00/m, AGK+W&G 4.00/m. Executed 14,000 m (70 %); no compensating increases elsewhere.
- Unrecovered fixed BGK: 6,000 m × 6.00 = EUR 36,000 → +2.57 EUR/m on 14,000 m.
- Unrecovered AGK/W&G on the missing 6,000 m: 24,000 → +1.71 EUR/m (argued; partly disputed in commentary [verify]).
- New EP = 38.00 + 2.57 (+ 1.71) = **EUR 40.57 (42.29)/m** → additional EUR 36,000 (60,000).
- Offset check: if other items exceeded 110 % and generated extra BGK cover ≥ 36,000 → no increase.
**Result**: claimable 36,000 secure, 24,000 arguable; document the Urkalkulation split now (deposit EFB 221/223 consistently).

### WE-4 Penalty clause check (BGH VII ZR 42/22)
Unit-price contract DN 1400 water main, order sum EUR 48.0 m net; AVB: "0.2 % of the order sum per working day of delay, max 5 % of the order sum". Final account EUR 42.0 m.
- Cap 5 % × 48.0 = 2.40 m > 5 % × 42.0 = 2.10 m → clause refers to the original order sum in a unit-price contract → **likely void** (whole penalty falls; statutory delay damages remain, uncapped).
- If drafted correctly (base = final net remuneration): 30 WD × 0.2 % × 42.0 m = 2.52 m → capped **2.10 m**.
- Pricing: P(delay ≥ 30 WD) = 10 % [ANNAHME] → EV 210,000 if valid; uncapped damages scenario (client loss of supply contract 4.0 m, P 5 %) = 200,000.
**Paradox**: the void penalty is not good news – propose a valid penalty (0.1–0.2 %/WD, cap 5 % of final net sum) as **exclusive** remedy for delay → caps exposure at ~2.1 m.

### WE-5 Securities: over-securitisation and aval cost
V = EUR 60 m, 24 months execution, acceptance at month 26, warranty 5 years. AVB: 10 % performance bond at signature; 5 % warranty bond also at signature; plus 10 % retention on interim payments until 5 % of V is reached.
- Peak security during execution: 10 % + 5 % + 5 % = **20 % of V (12 m)** → over-securitisation (BGH VII ZR 164/12; VII ZR 29/13) – Must item; target ≤ 10 % during execution, warranty 5 % after acceptance against release of performance bond.
- Aval cost at 0.8 % p.a. [ANNAHME]: performance 6.0 m × 0.8 % × 2.2 yr = 105,600; warranty 3.0 m × 0.8 % × (2.2 + 5.0 + 0.1) yr = 175,200 → **280,800**.
- Retention financing: average 2.0 m held over 1.8 yr at 6 % cost of capital = **216,000**.
- Aval line usage 9.0 m (+3 m retention cash) – treasury must confirm capacity with German/EU sureties.
- Target structure saves: warranty bond only from acceptance (3.0 × 0.8 % × 5.1 = 122,400 → –52,800) and no retention (–216,000) = **EUR 268,800 (0.45 % of V)**.

### WE-6 § 642 BGB compensation for archaeology standby
DN 1200 spread (front-end: ROW + trench + lowering), contract includes "standby for archaeology up to 4 WD per event included". Event: rescue excavation stops the spread 10 WD; client confirms daily.
- Compensable days: 10 – 4 = 6 WD (included days are contractual; check "per event" vs "in total" wording – ambiguity against client, § 305c(2)).
- Agreed remuneration share of idle resources per WD from the Urkalkulation: labour 16 workers × 9 h × 58 EUR = 8,352; plant (3 sidebooms, 3 excavators, 2 dozers, vehicles) 7,400; total 15,752; saved costs (fuel, wear) –1,900 → 13,852.
- Surcharges AGK 9 % + W&G 4 %: 13,852 × 1.09 × 1.04 = 15,703 EUR/WD.
- Compensation = 6 × 15,703 = **EUR 94,218** (+ VAT – compensation is treated as subject to VAT [verify]); time: EoT 6 WD + 1 WD restart (§ 6(4)).
- Not claimable under § 642: later productivity loss in winter (VII ZR 16/17) → requires § 6(6) proof or a § 2(5) order.

### WE-7 Liability: uncapped AVB vs. cap – EV for pricing
Works within 10 m of a live 84-bar DN 900 gas line over 6 km. TPL policy EUR 20 m per event, deductible 25,000; AVB: unlimited liability incl. consequential loss, no cap.
- Events: minor utility strikes 5/yr × 2 yr × 25,000 deductible = 250,000 (operational, priced in BGK anyway).
- Major event (rupture, supply interruption) P = 0.5 % [ANNAHME], loss 60 m → uninsured excess 40 m × 0.5 % = **200,000** EV; with cap 100 % V (= 45 m): excess min(60,45) – 20 = 25 m × 0.5 % = 125,000; with exclusion of indirect loss (40 of 60 m indirect): direct 20 m fully insured → EV ≈ 0.
- Treatment: Must – cap + exclusion of indirect loss; fallback raise TPL to 50 m (premium +60–120 k [ANNAHME]); price residual EV 125,000–200,000.

### WE-8 § 650f BGB security (private sector client)
Private client (no public-law entity), contract EUR 40.0 m, ordered variations 3.0 m, paid on account 28.0 m. Client delays two invoices.
- Securable = unpaid agreed remuneration (40.0 + 3.0 – 28.0 = 15.0 m) + 10 % ancillary = **EUR 16.5 m**.
- Request in text form with reasonable deadline (7–10 working days [ANNAHME]); if not provided: right to refuse performance or terminate (§ 650f(5)) – after termination remuneration minus savings, 5 % presumption for unperformed part.
- Cost: client may demand reimbursement of security costs up to 2 % p.a. → max 330,000/yr; real aval cost of client's bank ~0.5–1 % → 82,500–165,000/yr.
- Non-waivable (§ 650f(7)) – any AVB waiver is void; never use against public-law entities (§ 650f(6) Nr. 1).

### WE-9 Limitation and bond release diary
Two partial acceptances: section A 15.04.2027, section B 30.09.2027.
- VOB/B (privileged) § 13(4): 4 years → A 15.04.2031, B 30.09.2031. BGB § 634a: 5 years → 15.04.2032 / 30.09.2032.
- Defect notified in writing (VOB/B) 10.03.2031 on A → § 13(5) Nr. 1: claim time-barred 2 years after receipt → **10.03.2033**; remedy accepted 01.06.2031 → new 2-year period for the remedied part → **01.06.2033**.
- AVB "written defect notice interrupts limitation" (restart full 5 years) → deviates from § 212 BGB; test § 307 – zweifelhaft; price provision 0.3–0.5 % of V.
- Bond: warranty bond expiry = last warranty end + 1 month → 30.10.2032 (BGB) – request release per section.

### WE-10 Delayed award and binding-period extension
Bid price base 03/2027, award planned 06/2027 with start 09/2027; client asks for a 6-month extension; award 12/2027, start 03/2028. V = EUR 80 m; cost structure labour 40 %, plant/fuel 25 %, materials (excl. free-issue pipe) 15 %, subcontracts 20 %.
- Escalation from shift (6 months) [ANNAHME rates p.a.]: labour 4.5 % → 32 m × 2.25 % = 720,000; plant/fuel 3 % → 20 m × 1.5 % = 300,000; materials 3 % → 12 m × 1.5 % = 180,000; subs 3.5 % → 16 m × 1.75 % = 280,000 → **EUR 1.48 m (1.85 % of V)**.
- Season effect: start moves into wet season (soil-protection stops) – PLN to quantify.
- Legal: consent to extension in text form **with reservation** ("Die Zustimmung zur Bindefristverlängerung erfolgt unter Hinweis darauf, dass sich die Ausführungsfristen entsprechend verschieben und Mehrkosten nach Maßgabe der Rechtsprechung (BGH VII ZR 11/08) geltend gemacht werden.") – lawyer to confirm that this does not render the offer conditional in the specific procedure [verify].
- Claim basis after award: analogous § 2(5) VOB/B, price adjustment for shifted time.

### WE-11 Clause-matrix scoring extract (V = EUR 100 m)
| ID | Clause | Validity | P | I (EUR) | enf. | EV (EUR) | Prio | Treatment |
|---|---|---|---|---|---|---|---|---|
| K-07 | Unlimited liability incl. consequential loss | wirksam (statutory) | 0.5 % | 40 m | 1.0 | 200,000 | Must | cap + exclusion; price EV |
| K-12 | Warranty bond 5 % from order, unlimited time | zweifelhaft (with 10 % perf. bond) | 100 % | 0.40 m aval cost | 0.75 | 300,000 | Must | question + mark-up |
| K-18 | Claims notice 3 days, otherwise excluded | zweifelhaft (§ 307, § 650b/c) | 60 % | 1.5 m lost claims | 0.5 | 450,000 | High | notice register (avoid); mark-up 10 WD |
| K-21 | "Baugrundrisiko trägt der AN" in preamble | voraussichtlich unwirksam (§ 307(2), § 645) | 30 % | 3.0 m | 0.35 | 315,000 | Must | question + residual price |
| K-30 | Venue client's seat, German law | wirksam | – | – | – | 0 | Accept | – |
Total EV 1.265 m = 1.27 % of V → cost input; Must items to negotiation list.

Vorbereitende Einschätzung – Prüfung durch eine zugelassene Rechtsanwältin / einen zugelassenen Rechtsanwalt erforderlich.
