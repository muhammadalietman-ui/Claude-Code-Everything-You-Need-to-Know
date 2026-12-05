# METHODS – trenchless engineering for steel pipelines DN 600–1400

Conventions: SI units; g = 9.81 m/s²; steel E = 210,000 MPa, ν = 0.3, ρs = 7,850 kg/m³; L485ME fy = 485 MPa, L415 = 415, L360 = 360. All "typical" values are planning values – replace with soil report, supplier and client data. [verify] = not confirmed in a primary source.

---

## 1. Method selection matrix (steel product pipe, Germany)

| Method (DE) | DN range (practical) | Length (typical / max) | Ground | Groundwater | Accuracy | Main limits |
|---|---|---|---|---|---|---|
| Pipe ramming (Rammverfahren, unsteered, open-ended steel) | 150–2000 (up to 4000 with big hammers) | 20–60 m / ≈80 m | displaceable soils, gravel OK, no large boulders, no rock | above GW or dewatered (soil plug can blow) | ±1–2 % of L | vibrations (DIN 4150), no steering, sacrificial lead piece (≈1.5 m), heave at low cover |
| Auger boring (Bohrpress-/Pressbohrverfahren, unsteered) | 200–1500 | 30–60 m / ≈80–100 m | non-cohesive and cohesive, stones < ~1/3 auger opening | dewatered; not below GW in sand (face runs) | ±1 % of L (better with steering head on lead pipe) | auger refusal on boulders, overbreak/settlement, jacking force rises with length |
| Pilot-pipe jacking (gesteuerter Pilotrohrvortrieb, 2–3 phase) | 150–1200 [verify upper limit per supplier] | 30–80 m / ≈100 m | displaceable soils, no stones in pilot path | limited | ±1–2 cm (theodolite/camera on pilot) | displacement pilot cannot pass stones; 3 phases = slower |
| Microtunnel / pipe jacking (AVN slurry, EPB) | 250–3000+ (casing for gas usually DN 1200–1800) | 100–500 m / >1,000 m with IJS | all soils incl. boulders (crusher), rock with disc cutters | yes (slurry balance) | ±2–5 cm | two shafts, jacking pipes (concrete/GRP/steel), carrier pull-in + annulus grout, cost |
| Direct Pipe (one-pass: AVN micro-TBM pushed by Pipe Thruster on the product pipe) | 30–60" (DN 750–1500) | 100–800 m / ≈1,500–1,900 m records | sand, silt, clay, gravel, boulders (crusher); rock limited | yes | ±5–10 cm [verify] | full-length string on rollers behind thruster; no IJS → stuck pipe is the main risk; thruster 300/500/750 t |
| HDD (Horizontalspülbohrung) | up to 48–56" (DN 1200–1400); larger exceptional | 200–1,500 m for DN 1000; >2 km for smaller | sand, silt, clay ideal; gravel/cobbles difficult (hole collapse); rock with mud motors/hole openers | yes | pilot ±1 % of depth / ±1–2 m lateral at exit typical [verify spec] | entry/exit angles need space; full string laydown; hydrofracture under shallow cover; pull force |

Selection logic (score each drive): (1) obstacle owner requirement (casing? method prescribed?), (2) length vs method window, (3) ground: stones/boulders, gravel at entry/exit, GW head, (4) cover and settlement tolerance, (5) space for entry/exit and string, (6) environment (frac-out risk in water/WSG, noise 24 h), (7) cost and schedule. Price the permitted method; offer alternative only where admitted.

---

## 2. HDD geometry and bending

Profile: entry tangent (angle αE, typically 8–14° for large steel) → sag bend R → horizontal under obstacle → overbend R → exit tangent (αX 5–10°).
- Vertical drop of a bend: Δz = R·(1 − cos α); horizontal length of a bend: Δx = R·sin α; arc length = R·α(rad).
- Minimum design radius (planning): **R ≥ 1,200·D** (D = OD in m) → elastic bending stress **σb = E·D/(2R) = 210,000/2,400 = 87.5 MPa for every diameter** (18 % of L485 fy, 21 % of L415, 24 % of L360). Check per PRCI: σb ≤ 0.75 fy when D/t ≤ 1,500,000/fy[psi] [verify]. Tighter R raises stress linearly (R = 1,000·D → 105 MPa).
- Pilot tolerance: design with R_design ≥ 1.0–1.2 × R_min so local dog-legs do not undercut R_min; acceptance on 3-joint average curvature [verify spec].

### Table 2.1 – Large-diameter steel data (crossing wall, L485ME, mud 1.2 t/m³)
| OD × t [mm] | D/t | A [m²] | w pipe+coating [kN/m] | buoyancy mud 1.2 [kN/m] | net empty [kN/m] | water inside [kN/m] | net water-filled [kN/m] | R = 1200 D [m] | elastic collapse pcr [bar] | N = A·fy/1.5 [MN] |
|---|---|---|---|---|---|---|---|---|---|---|
| 610 × 12.7 | 48 | 0.0238 | 1.99 | 3.44 | −1.46 | 2.63 | +1.18 | 732 | 41.7 | 7.7 |
| 813 × 15.9 | 51 | 0.0398 | 3.22 | 6.11 | −2.89 | 4.70 | +1.81 | 976 | 34.5 | 12.9 |
| 1016 × 19.5 | 52 | 0.0610 | 4.85 | 9.54 | −4.69 | 7.35 | +2.66 | 1,219 | 32.6 | 19.7 |
| 1219 × 22.2 | 55 | 0.0835 | 6.58 | 13.74 | −7.16 | 10.63 | +3.47 | 1,463 | 27.9 | 27.0 |
| 1422 × 25.4 | 56 | 0.1114 | 8.73 | 18.70 | −9.96 | 14.49 | +4.52 | 1,706 | 26.3 | 36.0 |
(w includes ≈ 0.15 kN/m for 3LPE + GRP [ANNAHME]; pcr = 2E/(1−ν²)·(t/D)³, elastic, no ovality – apply SF ≥ 1.5–2 with ovality reduction.) Mud at 1.3 t/m³ raises buoyancy by 8 %. **All steel DN ≥ 600 float empty in drilling mud → ballast or buoyancy control is the default for DN ≥ 800.**

---

## 3. HDD pull force

### 3.1 Simplified segment method (PRCI-type, for tender)
For each segment i (straight or curved) from the pull end:
F_i = F_(i−1)·e^(μ·Δθ_i) + μ·|w_net|·L_i·cos θ ± w_net·L_i·sin θ + τ·π·D·L_i
- μ (pipe–soil/borehole friction) = 0.21–0.30 (PRCI uses 0.3) [verify]; τ fluid drag = 0.025 psi ≈ 172 Pa (PRCI) – DCA practice 50–350 Pa depending on mud and hole [verify]; capstan factor e^(μΣθ) for bends.
- Add surface friction of the part still on rollers: μ_roller ≈ 0.1 (rollers) / 0.3–0.5 (on ground) × w × L_surface; maximum pull is usually at the end of pullback (all pipe in hole) for ballasted pipe, or at mid-pull for buoyant pipe with long surface string.
- Rig selection: rig pullback ≥ 1.5 × F_max (DCA practice [verify]); check also push capacity for pilot/reaming in long drives and torque for reamer size.
- Pipe check: axial stress σt = F/A ≤ 0.9 fy (PRCI) with bending added: σt/(0.9 fy) + σb/(0.75 fy) ≤ 1.0 [verify]; external pressure from mud head (ρm·g·h) + hydrokinetic pressure vs pcr/SF.

### 3.2 ASTM F1962 four-point method (cross-check; originally for PE)
Points A (pipe enters hole), B (end of entry curve), C (start of exit curve), D (pipe at rig). With ν_a = surface friction, ν_b = borehole friction, w_a = pipe weight on surface, w_b = net buoyant weight in hole, α = entry angle, β = exit angle, L1 = surface length, L2…L4 bore segments, H = depth:
T_A = e^(ν_a α)·[ν_a w_a (L1+L2+L3+L4)]
T_B = e^(ν_b α)·[T_A + ν_b |w_b| L2 + w_b H − ν_a w_a L2 e^(ν_a α)]
T_C = T_B + ν_b |w_b| L3 − e^(ν_b α)·[ν_a w_a L3 e^(ν_a α)]
T_D = e^(ν_b β)·[T_C + ν_b |w_b| L4 − w_b H − e^(ν_b α)·(ν_a w_a L4 e^(ν_a α))]
plus hydrokinetic drag ΔT. [verify equation form against ASTM F1962-25a before use in a submittal]

---

## 4. Direct Pipe, microtunnel, auger: thrust

F_total = f_s·π·D_ext·L + F_face (+ F_steer)
| Method | f_s lubricated [kN/m²] | f_s unlubricated / after standstill [kN/m²] | F_face |
|---|---|---|---|
| Direct Pipe (bentonite in annulus, steel coated pipe) | 1–3 | 5–10 (jam after 24–72 h stop) | slurry support p_face × A_face + cutting 200–500 kN |
| Microtunnel concrete/GRP jacking pipe | 1–5 (sand 1–3, clay 2–5) | 5–15 | same |
| Auger boring steel | 10–15 | 15–25 | 250–300 kN (cutting + face) |
| Pilot-pipe phase 2/3 | 5–15 | 15–25 | low |
[all ranges: planning values from DWA-A 125 practice and published case data – verify against soil report and supplier; ANNAHME until then]
- Thruster/jack utilisation ≤ 0.8 lubricated; the jam case must stay ≤ max thrust or a recovery plan (pull-back with thruster, rescue shaft, second thruster/rig assist) must be priced.
- Microtunnel: plan interjack stations (IJS) where F > 0.8 × min(permissible pipe jacking force, main jack); first IJS typically 50–100 m behind the machine.
- Steel product pipe: N_allow = A·fy/1.5; jacking pipes per DWA-A 161 / manufacturer.

---

## 5. Pits and thrust walls
- Launch pit length (jacking): L = pipe length (3 m concrete, 6–12 m steel) + machine/jack frame (3–5 m) + thrust block (1–1.5 m) + working space → **12–15 m for 6 m pipes, 18–24 m for 12 m steel pipes**; width = OD + 2 × 1.0–1.5 m (≥ 4 m for DN 1000). Reception pit: machine length + 2 m (≈ 6 × 4 m). Direct Pipe: shallow inclined launch pit 10–20 m long for the machine and thruster entry; thruster sits on concrete foundation/anchored to sheet piles; reception pit or exit at ground.
- Thrust wall: available resistance R = η·½·γ'·h²·Kp·b (+ cohesion terms); Kp (Rankine) = (1+sin φ)/(1−sin φ); η ≤ 0.5–0.67 mobilisation for limited displacement [verify EAB]. Thrust block spreads load over sheet piles + concrete.
- Hydraulic heave/uplift in pit sole (DIN 1054 HYD/UPL) and dewatering → GEO.
- Depth > 5 m or adjacent traffic → calculated shoring (DIN 4124); pile length = H + embedment (≥ 3 m or 0.8·H planning).

## 6. Hydrofracture – Delft method (cohesionless/cohesive, cavity expansion)
p_max = u + (p'_f + c·cot φ)·[(R0/Rp,max)² + Q]^(−sin φ/(1+sin φ)) − c·cot φ
with p'_f = σ'0·(1 + sin φ) + c·cos φ;  Q = (σ'0·sin φ + c·cos φ)/G;  u = pore pressure;  σ'0 = effective in-situ stress (isotropic assumption);  R0 = borehole radius;  Rp,max = allowable plastic radius (practice: 2/3·H in sand, 0.5·H in clay [verify]); G = shear modulus.
Undrained clay alternative: p_max = σ0 + c_u·[1 + ln(G/c_u · …)] (cavity expansion, use with care).
Required pressure: p_req = ρ_m·g·(z_hole − z_return) + Δp_annulus (≈ 0.3–1.5 kPa/m during pilot depending on hole/rod size, rate and mud rheology [ANNAHME]; compute with Bingham/power-law if a submittal).
Acceptance: SF = p_max/p_req ≥ 2.0 sand / 1.5 clay (practice; literature shows Delft over-predicts in sand) → else mitigate.
Mitigation: deeper profile, conductor casing at entry/exit, pilot from both sides (intersect), lower mud density (desander/centrifuge), lower pump rate/ROP, clean hole (swab), pressure-while-drilling (PWD) sub with alarm, monitored zone under obstacle, response plan (containment, vac trucks).

## 7. Drilling fluid and spoil
- Final hole Ø: D_hole ≈ 1.3–1.5 × OD (DN ≥ 800: OD + 300–500 mm) [verify DCA]. Hole volume V = π/4·D_hole²·L.
- Reaming steps: pilot (8½–12¼") → 2–4 passes (e.g. DN 1000: 24"/36"/48"/56–60"), each pass +250–400 mm; + swab/cleaning pass with barrel reamer.
- Fluid-to-soil ratio (pumped mud per m³ excavated): sand 3–5, clay 4–6 (clay needs more to transport); with recycling (shakers, desanders, desilters, centrifuge) 80–90 % reused.
- Bentonite: 30–60 kg/m³ (sand), 20–40 kg/m³ + polymers (clay inhibition); soda ash for hard/saline water (pH 8.5–10).
- Disposal (to price): **1.4–1.7 × V** (separated wet cuttings with retained mud + final surplus mud + pit clean-out); calibrated 1.59 on one DN 1000 drive in sand/silt/clay. Waste routes: dewatering + landfill/land application (permit), recycling plant; transport 10–25 m³ per truck.
- Annulus grout (if required): (D_hole² − OD²)·π/4·L, cement-bentonite ≥ 1 N/mm² [per LV].

## 8. String laydown, breakover, ballast, coating
- Laydown length = HDD length + 20–50 m (pull head, tie-in, tolerance); straight in line with the exit tangent for ≥ 100–200 m, then elastic curve allowed (R ≥ R_min laying per G 463 [verify]); rollers every 12–20 m (load per roller = w·spacing), 2–4 sidebooms/cranes on the breakover for DN ≥ 800.
- Breakover: lift height h = R·(1 − cos αX) over length R·sin αX → keep αX small for large DN (DN 1016, R 1,219 m: 6° → 6.7 m / 128 m; 8° → 11.9 m / 170 m; 10° → 18.5 m / 212 m) – a support structure/rollers on ramps or cranes are needed when h > ~3 m.
- If no space for a full-length string: two (or more) sections with a tie-in weld during pullback (stop 6–12 h: weld + NDT + FJC) → high stuck-pipe risk; price it as an explicit risk and get client approval.
- Ballast: fill pipe with water (internal water w_W = π/4·d_i²·ρ_w·g) progressively or fully; for DN ≥ 1000 often partial fill (calculated so that w_net ≈ 0 to +1 kN/m); alternative internal PE pipe filled with water. Hold point: ballast plan, water source/discharge (WHG), freezing.
- Coating: 3LPE class S + abrasion-resistant overlay (GRP wrap or polymer concrete/epoxy ARO) over joints and often full length for rocky/gravel ground; FJC: HDD-grade shrink sleeve with leading-edge protection or 2-component liquid epoxy/PU + ARO; 100 % holiday test (spark test, kV per coating thickness) before pull; after pull: current-injection/coating-resistance test vs client target; inspect pull head end (first 20–50 m) for damage.

## 9. Settlement and heave (roads, rail, foreign pipelines)
Gaussian trough (Peck): S_max = V_L·A_face/(√(2π)·i), i = K·z0 (K ≈ 0.25–0.45 sand, 0.4–0.6 clay), V_L = volume loss (DP/MT well controlled 0.5–1.5 %; auger 1–3 %; ram heave possible at cover < 10 D). Alarm/stop values from owner (rail typically mm-level twist/level limits). Monitoring: zero reading, levelling points every 2–5 m along the axis ±15 m, daily during drive.

## 10. Failure modes and contingencies (design-in, then price)
| Failure mode | Method | Early signs | Prevention | Contingency (LV item / risk) |
|---|---|---|---|---|
| Hydrofracture / inadvertent return (frac-out) | HDD, DP, MT | pressure spikes, loss of returns, mud at surface | Delft check, casing, PWD, mud control | containment, clean-up, pause; Bedarfsposition clean-up/standby |
| Hole collapse / stuck pipe in pullback | HDD | rising pull, torque | swab pass, mud yield point, continuous pull, no tie-in stop | pull back/push with Pipe Thruster assist; abandon (Aufgabe der Bohrung) + re-drill parallel |
| Pilot deviation / dog-leg | HDD | curvature over limit | gyro/wireline + surface coil, survey every rod | re-drill section, intersect |
| Lost tools / twisted-off drill string | HDD | torque loss | rod inspection, torque limits | fishing; abandon |
| Coating damage | HDD, DP, auger | current injection result | ARO, clean hole, swab | locate/excavate (if accessible) else accept with CP margin; re-pull new string |
| Buckling/collapse under mud head | HDD (empty pipe, deep) | – | ballast/water fill, pcr check | – |
| Machine stuck / thrust exceeds capacity | DP, MT | thrust trend | lubrication, no long stops, 750 t thruster, shorter drives | pull back with thruster (DP), rescue shaft, IJS (MT) |
| Face instability / settlement | DP, MT, auger | slurry/volume balance | correct support pressure, volume control | grouting, traffic restriction |
| Boulders / obstacles | all | torque/thrust spikes, steering loss | ground investigation, crusher | obstacle removal Bedarfsposition (St/h), rescue shaft |
| Ram refusal / auger refusal | ram, auger | no advance | hammer size, lubrication | change method (MT/pilot), second pit |
| Base heave / water ingress in pit | pits | piping, boils | watertight shoring, UW concrete, wells | pumping, standby |
| Settlement of road/rail beyond alarm | all | monitoring | volume loss control | stop, grouting, owner notification |

## 11. Worked examples (all numbers computed)

**WE-1 Bending stress and radius DN 1016 × 19.5 L485ME**
R_min = 1,200 × 1.016 = 1,219 m → σb = 210,000 × 1.016 / (2 × 1,219) = 87.5 MPa = 0.18 fy. Design profile with R = 1,500 m → σb = 71.1 MPa. A drawing with R = 1,200 m (< 1,219) gives 88.9 MPa – stress OK (0.18 fy), but below the 1,200·D planning rule → CHECK and RFI on accepted radius, not a structural failure. Margin vs 0.75 fy = 364 MPa: utilisation 0.24.

**WE-2 HDD pull force DN 1016 × 19.5, L = 500 m, bends 10° + 8°, mud 1.2 t/m³**
w = 4.85 kN/m; buoyancy 9.54; empty w_net = −4.69 kN/m; water-filled +2.66 kN/m. μ = 0.3, τ = 172 Pa, capstan e^(0.3 × 0.314) = 1.099.
Empty: friction 0.3 × 4.69 × 500 = 704 kN; drag 0.172 × π × 1.016 × 500 = 274 kN → F = (704 + 274) × 1.099 = **1,075 kN**; plus surface rollers early in pull 0.1 × 4.85 × 500 = 243 kN (not simultaneous with full in-hole friction).
Ballasted: 0.3 × 2.66 × 500 = 399 + 274 = 673 × 1.099 = **740 kN**.
Rig: 150 t (1,471 kN): empty 1.075 × 1.5 = 1,613 kN → util 1.10 NOT OK; ballasted 1,110 kN → util 0.75 OK. Without ballast → 250 t rig. Pipe: σt = 1,075/0.0610 = 17.6 MPa; σt/(0.9 fy) + σb/(0.75 fy) = 0.04 + 0.24 = 0.28 OK.
Lesson (calibrated on a DN 1000 drive of ≈430 m): a 150 t rig was sufficient with water ballast where the tender estimate had assumed ≥ 250 t.

**WE-3 Delft check, sand, φ' = 32°, c = 0, G = 10 MPa, GW at surface, γ' = 9 kN/m³, R0 = 0.15 m, Rp,max = 2/3 H**
Under the obstacle, H = 10 m: σ'0 = 90 kPa, u = 100 kPa, p'_f = 137.7, Q = 0.0048, [(0.15/6.67)² + 0.0048]^(−0.346) = 6.15 → p_max = 100 + 137.7 × 6.15 = **947 kPa**. p_req (mud 1.2, 250 m from entry, 0.5–1.0 kPa/m) = 118 + 125…250 = 243–368 kPa → SF 2.6–3.9 OK.
Exit zone, H = 4 m, 460 m from entry: p_max = **383 kPa**; p_req = 47 + 230…460 = 277–507 kPa → SF 1.38–0.76 → **frac-out risk** → mitigation: pilot intersect from exit side, conductor casing over first 30–50 m at exit, PWD alarm at 300 kPa, containment at exit pit.

**WE-4 Drilling fluid and disposal, DN 1016, L = 600 m**
D_hole = 1.5 × 1.016 = 1.524 m → V = π/4 × 1.524² × 600 = **1,094 m³**. Disposal 1.4–1.7 × V = **1,530–1,860 m³** (≈ 75–95 truck loads at 20 m³). Bentonite for ~1.5 × V mud made with recycling at 40 kg/m³ = 66 t (up to ~130 t if fluid ratio 3 and poor recycling). Annulus grout if required (hole 1.524, pipe 1.016): π/4 × (1.524² − 1.016²) × 600 = 608 m³. Check LV: a disposal item of 0.9 × V is ≈ 40 % low.

**WE-5 Direct Pipe thrust DN 1016, L = 500 m, TBM OD ≈ 1.05 m**
Lubricated f = 2 kPa: 2 × π × 1.05 × 500 = 3,299 kN + face 500 = **3.80 MN** → 500 t thruster (4.9 MN) util 0.77 OK. f = 3 kPa → 5.45 MN → needs 750 t (7.4 MN) util 0.74. Standstill f = 6 kPa → 10.4 MN > 750 t → recovery needs pull assist (HDD rig at exit) or a rescue shaft. Pipe: 10.4/19.7 = 0.53 OK. Decision: 750 t thruster for L > 300 m in DN ≥ 1000; 24 h operation to avoid standstill; bentonite injection along the string.

**WE-6 Auger boring DN 1016, L = 60 m, f = 15–20 kPa, face 300 kN**
F = 15 × π × 1.016 × 60 + 300 = **3.17 MN** (f = 20: 4.13 MN). 3 MN rig → util 1.06–1.38 NOT OK → bentonite lubrication (f → 8–10 kPa: 1.8–2.2 MN) or 400 t auger rig; for L ≥ 45 m in DN 1000 always price lubrication.

**WE-7 Microtunnel casing DN 1400 concrete jacking pipe (OD 1.72 m), L = 350 m, sand under GW**
Skin 2 kPa × π × 1.72 × 350 = 3,782 kN; face 200 kPa × π/4 × 1.75² = 481 kN; cutting 300 kN → **4.56 MN**. If permissible pipe jacking force (manufacturer/DWA-A 161) is e.g. 5.5 MN [ANNAHME] → util 0.83 → plan 2 IJS (at 80 m and 200 m) to cover standstill case (f 5 kPa → 10.2 MN).

**WE-8 Thrust wall for a 3 MN auger drive, pit H = 4 m, b = 4 m, sand φ = 32°, γ' = 10 kN/m³**
Kp = 3.25; Ep = ½ × 10 × 4² × 3.25 × 4 = **1,041 kN** → with η = 0.5 mobilised 520 kN ≪ 3,000 kN → thrust block must transfer load deeper/wider: concrete block + sheet piles to 9 m behind the pit, or anchor to a deadman; H_eff 5 m, b 5 m → Ep = 2,034 kN, still < 3 MN at η 1 → design a reinforced thrust structure (GEO statics) – pits for auger ≥ 45 m are a statics item, not a lump-sum.

**WE-9 Laydown and breakover DN 1016, HDD 600 m, exit 8°, R 1,219 m**
String 600 + 40 = 640 m straight in line; rollers at 15 m → 43 rollers, 73 kN each (4.85 × 15); breakover lift 11.9 m over 170 m → reduce exit angle to 6° (6.7 m over 128 m) or set a ramp; 3 sidebooms (≥ 70 t class) during pull. Hydrotest water for pre-test: π/4 × 0.977² × 640 = 480 m³ (PIP).

**WE-10 Settlement under a county road, DP OD 1.05 m, z0 = 3.0 m, sand K = 0.4**
A_face = 0.866 m², i = 1.2 m. V_L 1 % → S_max = 0.00866/(2.507 × 1.2) = **2.9 mm**; V_L 3 % → 8.6 mm. Typical road alarm 10 mm/stop 20 mm [ANNAHME owner] → OK; at 1.5 m cover with V_L 3 %: i = 0.6 → 17 mm → near stop value → justify ≥ 2·Da cover.
