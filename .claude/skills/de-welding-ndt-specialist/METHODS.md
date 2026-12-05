# METHODS – Welding & NDT engineering methods with worked examples

Notation: D = outside diameter (mm), t = wall (mm), L_j = joint length (m), ρ = 7.85 kg/dm³. All results are planning values; replace with WPS/WPQR and site data when available. Tag inputs you did not get from documents as [ANNAHME].

---
## 1. Weld population (Schweißnahtmengen)

**Formula.** N_main = L_route / L_j ; N_total = N_main × (1 + e_bend + e_pup + e_trans + e_tie) + N_golden + N_station
- e_bend: cold field bends are normally in a joint (no extra weld); induction/factory bends and segment bends add 1–2 welds each.
- e_pup: cut-to-fit pups at crossings, PIs, transitions: 2–5 %.
- e_trans: wall transitions (line/crossing wall): 2 welds per crossing if transition pups used.
- e_tie: tie-ins = number of string breaks (crossings, archaeology/environment gaps, roads, ditches, section ends): open land 1 per 300–600 m, fragmented German routes 1 per 100–250 m.
- **Mechanised share** = welds in strings ≥ 300–500 m on one D × t / N_total. Typical Germany: 55–70 %; open land abroad: 80–90 %.

**Worked example 1 – weld population, DN 1000, 30 km, 18 m joints (anonymised site lesson).**
- N_main = 30,000 / 17.9 = 1,676 (effective joint 17.9 m after bevel/cut losses).
- Typical evidence on a fragmented German gas route: factor ≈ 1.10 → ≈ 1,850 welds (≈ 62 welds/km); ≈ 62 % mechanised (≈ 1,150), ≈ 38 % manual (≈ 700 = 23 manual welds/km).
- Use: firing line sized on ~1,150 welds; tie-in/manual crews on ~700 welds. **Lesson: in fragmented German routes one third of welds are manual – size the tie-in crews on that, not on "2 tie-ins per km".**

---
## 2. Weld metal and arc time

**Groove area** (single V, included angle 2β, root gap b, root face c):
A = b·t + (t − c)²·tanβ + A_cap ; A_cap ≈ ⅔·w·h (w = cap width, h = reinforcement 1.2–1.5 mm)
Compound narrow bevel for mechanised GMAW (≈ 5° side wall, effective bottom width ~4 mm): A ≈ 4·t + t²·tan5° + A_cap.
**Mass** m = A · π · (D − t) · ρ. **Arc time** T_arc = m / (n_welders · R_dep · f_duty)
| Process | R_dep (kg/h arc-on) | f_duty in station |
|---|---|---|
| SMAW cellulosic (111, downhill) | 1.2–1.8 | 0.45–0.55 |
| SMAW basic low-H (111, uphill) | 1.0–1.4 | 0.40–0.50 |
| FCAW-G / MCAW (136/138) manual/semi | 2.0–3.0 | 0.40–0.55 |
| Mechanised GMAW bug (135), per torch | 2.5–3.5 | 0.70–0.80 |
| Self-shielded FCAW (114) | 1.8–2.5 | 0.45–0.55 |

**Worked example 2 – weld metal per joint (computed).**
| D × t (mm) | Manual 60° V, b 2, c 1.6 | Mechanised narrow bevel |
|---|---|---|
| 610 × 12.7 | 114 mm² → 1.68 kg | 71 mm² → 1.05 kg |
| 1016 × 16.9 | 192 mm² → 4.72 kg | 100 mm² → 2.46 kg |
| 1016 × 19.5 | 250 mm² → 6.14 kg | 119 mm² → 2.92 kg |
| 1219 × 20.6 | 277 mm² → 8.17 kg | 127 mm² → 3.76 kg |
| 1422 × 22.0 | 313 mm² → 10.8 kg | 138 mm² → 4.77 kg |
| 2235 × 22.5 | 326 mm² → 17.8 kg | 142 mm² → 7.76 kg |
Result: the narrow bevel halves the weld metal (−48 % at DN 1000) – that, not torch speed, is the main productivity gain of mechanised welding. A 16.9 → 19.5 mm wall transition increases manual weld metal by 30 %.

---
## 3. Firing line takt and welds/day

**Model.** Each station i has time T_i = (m_i / (n_i · R_dep · f_duty)) + T_move (1.5–2.5 min). Takt = max(T_i). The front end (line-up + root) usually governs.
**Welds/day** W = (T_shift − T_breaks − T_start/stop) / Takt × η (η = 0.80–0.90 for pipe supply, clamp problems, weather).
**Metres/day** = W × L_j. **Operators** = Σ n_i + relief (10–15 %).

**Worked example 3 – mechanised GMAW firing line DN 1000 × 16.9 (2.46 kg/joint).**
Inputs: 9 h shift, 45 min breaks/start-up, η = 0.85, bugs 3.0 kg/h (fill), 2.4 kg/h (cap), duty 0.75, move 2 min.
- Front end: line-up with internal clamp 4.0 + root by 2 external bugs (copper backing) 4.5 + release/move 1.0 = **9.5 min**.
- Hot pass (0.25 kg, 2 bugs): 0.25/(2·3.0·0.75)·60 + 2 = 5.3 min.
- Fill (1.56 kg, 3 stations × 2 bugs): 0.52/(4.5)·60 + 2 = 8.9 min each.
- Cap (0.40 kg, 1 station × 2 bugs): 0.40/(2·2.4·0.75)·60 + 2 = 8.7 min.
- Takt = 9.5 min (front end). W = (540 − 45)/9.5 × 0.85 = **44.3 welds/d → 793 m/d** (17.9 m joints). Margin: next slowest station 8.9 min = 6 % reserve.
- Operators: root 2 + hot 2 + fill 6 + cap 2 + relief 2 = **14**; line-up crew, bevel crew and sidebooms see `PRODUCTION_RATES.md`.
- Check vs demand: if the schedule needs 6–7 welds/WD (fragmented German front), utilisation = 15 %. Run in campaigns (1–2 weeks per released ≥ 2–5 km) instead of continuous; relocate between campaigns; keep the crew on tie-ins in between.

**Manual SMAW firing line (stovepipe, cellulosic downhill).** Root 2 welders 10–14 min; hot pass 2 welders immediately (≤ 5–10 min after root); fill 2–4 stations; cap 1–2 stations. Takt 18–25 min at DN 1000 → 18–28 welds/d with 12–16 welders.

---
## 4. Preheat (DIN EN 1011-2 method B, CET)

CET = C + (Mn+Mo)/10 + (Cr+Cu)/20 + Ni/40 (%), valid CET 0.2–0.5, d 10–90 mm, HD 1–20 ml/100 g.
T_p = 697·CET + 160·tanh(d/35) + 62·HD^0.35 + (53·CET − 32)·Q − 330 (°C), Q = heat input kJ/mm.
Also check CE_IIW = C + Mn/6 + (Cr+Mo+V)/5 + (Ni+Cu)/15 and Pcm (ISO 3183 PSL2 limits for L485ME typically Pcm ≤ 0.25 [verify]).

**Worked example 4 – preheat L485ME, typical TM chemistry [ANNAHME: C 0.08, Mn 1.60, Mo 0.05, Cr 0.05, Cu 0.05, Ni 0.10].**
CET = 0.08 + 0.165 + 0.005 + 0.0025 = **0.253**; CE_IIW = 0.38; Pcm = 0.18.
| HD (ml/100 g) | Q (kJ/mm) | Tp d = 16.9 | Tp d = 19.5 | Tp d = 22.5 |
|---|---|---|---|---|
| 5 (GMAW/FCAW H5) | 0.5 | 17 °C | 27 °C | 36 °C |
| 5 | 0.8 | 12 °C | 21 °C | 31 °C |
| 10 (basic SMAW, poor storage) | 0.5 | 47 °C | 56 °C | 66 °C |
| 15 | 0.5 | 68 °C | 78 °C | 87 °C |
Result: with low-H processes the calculated preheat is low; **the spec minimum (typically 50–100 °C) and moisture removal govern**. Cellulosic electrodes (HD 30–60) are outside method B's range → practice 100–150 °C, hot pass within 5–10 min, interpass ≥ preheat, delayed NDT. For thick tie-ins (d = 22.5, two-sided heat sink) use the combined thickness rule of EN 1011-2 → add 20–30 °C [verify]. Induction preheat preferred (uniform, also dries the bevel); measure 75 mm from bevel with contact thermometer / temp. crayons.

---
## 5. Cooling time t8/5 and HAZ hardness (H2-ready)

3D (thick plate): t8/5 = (6700 − 5·T0) · Q · [1/(500 − T0) − 1/(800 − T0)] · F3
2D (thin plate): t8/5 = (4300 − 4.3·T0) · 10⁵ · Q²/d² · [(1/(500 − T0))² − (1/(800 − T0))²] · F2
Q = k·E (k: 0.8 GMAW/SMAW, 1.0 SAW); F2/F3 ≈ 0.9 for butt welds [verify factors]. Take the larger of 2D/3D (transition thickness).

**Worked example 5 – root pass hardness risk, L485ME 16.9 mm.**
| E (kJ/mm) | T0 | t8/5 3D | t8/5 2D | governing |
|---|---|---|---|---|
| 0.5 (Q = 0.4) | 20 °C | 1.5 s | 0.4 s | 1.5 s |
| 0.5 | 100 °C | 1.9 s | 0.5 s | 1.9 s |
| 0.5 | 150 °C | 2.3 s | 0.7 s | 2.3 s |
| 1.0 (Q = 0.8) | 100 °C | 3.8 s | 2.1 s | 3.8 s |
| 1.5 (Q = 1.2) | 100 °C | 5.7 s | 4.7 s | 5.7 s |
Result: root/hot passes of mechanised GMAW and cellulosic SMAW cool in **≈ 2 s** – martensitic HAZ, peak hardness can exceed 250 HV10 at CE_IIW ≈ 0.38 [verify by WPQR]. Measures: preheat 100–150 °C, hot pass tempering of the root (≤ 5 min delay), no stringer repairs < 50 mm, cap temper bead technique, hardness traverse at root/mid/cap in every WPQR incl. repair WPQR. For H2 tenders: price 1 extra WPQR iteration (≈ 25–40 kEUR each [ANNAHME]) and 4–8 weeks.

---
## 6. Tie-in and golden-weld cycle

T_cycle = T_cut/bevel + T_align + T_preheat + T_weld (§2) + T_cool/VT + T_move ; per day = (T_shift·η)/T_cycle.
Pit excavation, shoring and dewatering are separate (GEO crew); if done by the tie-in crew add 2–4 h.

**Worked example 6 – manual low-H tie-in DN 1000 × 16.9, 4 welders.**
- Weld: 4.72 kg / (4 × 1.3 kg/h × 0.45) = 2.0 h.
- Cut + bevel (2 ends, clamshell cutter / bevel machine) 0.75 h; align with external clamp + sidebooms 1.0 h; preheat 0.5 h (induction); cool/VT/move 0.9 h → T_cycle = **5.2 h**.
- 10 h day, η = 0.85 → 8.5/5.2 = **1.6 welds/d** (dry pit); wet pit/peat ×0.75 → **1.2/d**.
- Demand 700 manual welds in 160 WD = 4.4/WD → 4.4/1.6 = **2.7 crews → 3 tie-in crews** (2 if tie-ins start right behind lowering and run continuously). Golden weld: 1.5–3 crew-days each incl. delayed NDT and release.

---
## 7. NDT capacity and crews

Crews_method = (welds/WD of that type) / (rate per crew) × (1 + standby share). Standby/waiting 15–35 % (site evidence: 2 standby days in a 4-day week happen when welding stalls).
**Worked example 7 – NDT plan for ≈ 1,850 welds.**
- Mechanised 1,150 welds in campaigns at up to 44/d → crawler RT at 35/d = 1.26 crews in campaigns → **1 crawler crew + extended shift**, or **AUT at 60/d (1 system)** – AUT also gives same-shift feedback.
- Manual 700 welds over 160 WD = 4.4/WD → gamma DWSI at 8/d = 0.55 → **1 DWSI crew**, plus 1 UT/PAUT technician (laminations at cut ends, transitions, golden welds), MT with repair crew.
- Cost check: per-weld price × welds × (1 + standby 25 %) + mobilisations; site evidence ≈ 450–480 EUR/weld DN 1000 RT incl. standby [ANNAHME 2026 price level].

---
## 8. Repair and cut-out economics

Repairs R = N × r ; cut-outs C = R × c (c = 5–15 %). Cost = R × (repair 1,200–2,500 EUR) + C × (cut-out 5,000–9,000 EUR incl. new weld, NDT, pipe loss 0.6 m, extra tie-in, coating) [ANNAHME price level].
**Worked example 8 – 1,800 welds.**
| r | Repairs | Cut-outs (10 %) | Cost (1,800 / 6,500 EUR) |
|---|---|---|---|
| 3.0 % | 54 | 5.4 | 132 kEUR |
| 5.0 % | 90 | 9.0 | 221 kEUR |
| 8.0 % | 144 | 14.4 | 353 kEUR |
Plus schedule: each repair 2–4 h of a repair crew + re-NDT ≥ 24 h; repairs after coating/lowering cost 3–5× more. **Pricing 3 % when the evidence is 7–8 % under-prices ≈ 220 kEUR per 1,800 welds.**

---
## 9. Weather – dew point and productive factor
Dew point (Magnus): γ = ln(RH/100) + 17.62·T/(243.12 + T); Td = 243.12·γ/(17.62 − γ). Surface ≥ Td + 3 K for welding bevel and coating.
**Worked example 9.** T = 5 °C, RH = 90 % → Td = 3.5 °C; steel at 4 °C → only 0.5 K margin → **preheat/induction drying mandatory, shelter**. Winter productive factor (Nov–Feb, Germany) 0.75–0.85 with shelters, 0.55–0.70 without.

---
## 10. Qualification timeline (backward pass from first production weld)
| Step | Duration |
|---|---|
| pWPS + coupon request (client free-issue pipe) | 1–2 wk (RFI early) |
| WPQR welding + NDT | 1 wk |
| Mechanical testing (accredited lab), Charpy, hardness, macro | 2–4 wk (H2 toughness/CTOD 4–8 wk more) |
| Sachverständiger / client approval | 1–2 wk |
| Welder tests (project test) per batch of 8–12 | 1 wk welding + 1–2 wk results; failure 10–25 % |
| Mechanised operator training on system (new crew) | 2–4 wk |
| **Total WPQR → production** | **6–10 wk; H2 10–16 wk** |
Welders to test = need × 1.15 (sickness/rotation) / (1 − failure). Example: 26 production welders → 26 × 1.15 / 0.8 = **38 tests**.
