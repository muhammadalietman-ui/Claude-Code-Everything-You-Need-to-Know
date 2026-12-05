# German Engineering Team – Claude Code Skills

Fifteen skills that act as senior German Fachingenieure for a large-diameter steel water pipeline (open-cut, agricultural land, NRW, mining-law area, road crossings in RC casings, 30 kV cables and fibre ducts). They hold general professional expertise only; all project data is read at runtime from the private folder `siteops-twin/data/private/` and must never be committed, published or sent externally.

Each role skill is a package: `SKILL.md` (work procedure, decision rules, quality gate) plus `STANDARDS.md`, `METHODS.md` (formulas, worked examples), `PRODUCTION_RATES.md`, `LV_POSITION_PLAYBOOK.md` and `CHECKLISTS.md`.

## Skills
| # | Skill | Role |
|---|---|---|
| 1 | `de-pipeline-engineer` | Rohrleitungsbau (gas + water): handling, bending, lowering-in, buoyancy, coating, testing, drying |
| 1a | `de-welding-ndt-specialist` | WPS/WPQR, welder qualification, welds/day, NDT, repair rates, H2 hardness |
| 2 | `de-geotechnical-earthworks-engineer` | Trenches, Homogenbereiche, Verbau, bedding, compaction, dewatering, buoyancy |
| 3 | `de-soil-protection-expert` | Bodenkundliche Baubegleitung, DIN 19639/19731, recultivation |
| 4 | `de-crossing-structural-engineer` | Open-cut and casing crossings (roads, rail, water, existing HP lines), statics, RSA 21, agreements |
| 4a | `de-trenchless-engineer` | HDD, Direct Pipe, microtunnel, pipe jacking, auger bore, ram, pilot pipe |
| 5 | `de-cable-ducts-engineer` | 30 kV cables, fibre micro-ducts, earthing, AC interference |
| 6 | `de-survey-measurement-engineer` | Survey, Aufmaß VOB/B §14, REB, GAEB, Markscheider, as-built |
| 7 | `de-hse-mining-law-coordinator` | HSE, SiGeKo, BBergG/Betriebsplan, lifting, UXO, rescue |
| 8 | `de-environment-archaeology-permits` | Species protection, LBP, WHG, DSchG NRW/LVR, waste, noise |
| 9 | `de-planning-scheduler` | P6/TILOS, spreads, calendars, VOB/B §§5/6 |
| 10 | `de-cost-estimator-vob` | Zuschlagskalkulation, EFB, Nachträge, escalation, securities |
| 11 | `de-procurement-subcontracting` | NU market, VOB/B subcontracts, compliance, Preisspiegel, long-lead |
| 12 | `de-subcontract-manager` | Nachunternehmermanagement: VOB/B subcontracts back-to-back, compliance, variations, payments, close-out |
| 13 | `de-construction-lawyer` | Bau- und Vergaberecht: tender law, contract review, liability, ARGE, claims (assessments for review by a qualified lawyer) |
| 14 | `de-market-knowledge` | Shared glossary DE/EN/IT, German market practices, references (books, guidelines, associations, catalogues) |
| 15 | `engineering-review-board` | Orchestrator: convenes the board, clash sessions, LOD ladder, deliverables register |

## Use in Claude Code
- Skills in `.claude/skills/<name>/SKILL.md` load automatically when Claude Code starts in this repository; Claude picks them by their description, or you name them ("use de-crossing-structural-engineer …").
- Start with the orchestrator, e.g.: "Convene the board on CL-023", "Raise LOD of crossing <crossing-ID> to 300", "Build the deliverables register".
- Board outputs are written to `siteops-twin/data/private/tender_dev/engineering_board/` (private, git-ignored).

## Upload to claude.ai
1. Use the ZIPs in `siteops-twin/data/private/tender_dev/engineering_skills/` (one per skill; each contains the skill folder with `SKILL.md`).
2. claude.ai → Settings → Capabilities → Skills → upload each skill ZIP separately.
3. Project files from the private folder are not included – upload them only to a private claude.ai project if your confidentiality rules allow.

Norms and editions cited in the skills must be checked against the current version before use.
