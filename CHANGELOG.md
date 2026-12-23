# Changelog

Milestone history of the private engine. Dates are completion dates. "Conditionally approved" means the owner accepted the automated work while the human checks it lists stay open.

## V5: consumer experience

| Milestone | Date | Summary | Status |
|---|---|---|---|
| M2 Visual design system and application shell | 2026-12-22 | The desktop app opens in a new shell: Home, My Games, Asset Library, Settings and New game, in a dark and a light theme, with one set of components, keyboard use and a visible focus ring. The new pages show real records and are transitional; every earlier page stays available in a classic view. New tests found and fixed a crash in the focus ring | Conditionally approved for development progression only; the owner's visual review is open |
| M3 Home and game management | 2026-12-22 | Home takes a game idea in the user's own words. My Games is a visual library of the real projects with search, groups and sorting, and with rename, duplicate, archive, restore and a delete that can be undone. A game can be opened as a new copy in Roblox Studio; the start is tested with a stand-in only. Four rounds of independent review with 82 confirmed findings were worked through; four smaller points are recorded for the next milestone | Implemented with documented limitations; conditionally approved for development progression only; the owner's review is open |
| M4A Natural-language game creation | 2026-12-23 | A new page leads from an idea to a plan in everyday words, lets the user change the plan in their own words, and builds only from the plan they saw. One press starts one piece of work, also after a crash; work can be stopped, continued and tried again, and finished parts are kept. Copied games get their own save data names, quality checks refuse files from outside a game, and a change to a finished game reopens its checks. Four rounds of independent AI review with 127 confirmed findings, all fixed. Tested with a simulated AI only | Implemented with documented limitations; the owner's decision, a live run and a person's first use are open |
| M1 Product audit and consumer experience architecture | 2026-12-22 | All 23 pages of the desktop app and 37 engine capabilities audited; navigation, customer journeys, page designs, visual direction and a nine-milestone plan written; two interface prototypes measured, and the app stays on Qt Widgets. First code: a read-only layer that describes a game's state in plain words, without percentages the engine can't measure. The audit found two defects in how changes to finished games are handled; both are recorded and planned | Conditionally approved for development progression only; the owner's design review is open |

## V4: content factories and hardening

| Milestone | Date | Summary | Status |
|---|---|---|---|
| M11 End-to-end benchmarks and verification | 2026-12-22 | Two small games built through the normal workflow with live agents, the second reusing what the first produced; both pass every automated check and wait for a person to play them. Twelve games rerun or run in Studio. 25 defects found, 24 fixed, one of them a gap in static analysis. V4 development concluded | Conditionally approved for development progression only; V4 not certified |
| M10 Control Center integration | 2026-12-22 | The desktop app covers the whole resource library: browsing with real previews, search and filters, inspection of checks, licence and history, background generation jobs with cancel and retry, guarded library management, and figures computed from engine records. Decisions reserved for a person open in a terminal | Conditionally approved for development progression only; documented gaps and manual checks open |
| M9 Self-expansion and resource reuse | 2026-12-21 | Needs are answered from the library first, and only missing parts are written, under attempt limits. New resources are promoted by policy after a working game has used them; sensitive ones wait for a person. Extraction from finished games with provenance, rollback, a hash-chained decision ledger, and unproved ideas kept apart from verified knowledge. Demonstrated on three fixture games: 13 of 19 needs reused, 7 resources created, 6 promoted automatically, 1 held for a person | Conditionally approved for development progression only; documented gaps and checks open |
| M8 Resource validation, security and QA | 2026-12-21 | One assurance layer over every library: 19 versioned validators (Luau and Python static analysis, credential, personal-data and prompt-injection scanning, binary format parsers), a policy with enforced floors that fails closed, evidence-based certification levels bound to content hashes, gates inside each library's own lifecycle steps, a central quarantine, bounded remediation with rollback, and licensing as a separate axis. 703 resources evaluated, no blocking security finding; Assurance tab in the Control Center. Hardening: separate quarantine storage, test results bound to exact content, and AI-assisted repair with budgets and rollback (tested with simulated providers, not yet with a live model). The stricter evidence rule moved 176 resources from validated to experimental until their tests exist | Conditionally approved for development progression only; documented gaps and manual checks open |
| M7 UI/UX generation factory | 2026-12-21 | Design system with 7 themes and accessibility variants; 20 configurable components; a layout solver shared by previews and the Roblox runtime with safe areas and Roblox control zones; 19-rule layout and accessibility audit; gamepad focus; search-first generation with a bounded correction loop; 32 library resources. Hardening: per-device layout variants (a phone fix never changes desktop or console), adaptive components, shared touch-controls ownership and server-side intent validation; audit findings across the 5 templates down from 168 to 9 on 12 simulated device profiles. Validation pass: automated preview review fixed anchored-element placement near touch controls, a colour-only selection state and preview artefacts | Approved for development progression (implementation approval, not production-readiness); manual validation outstanding (M6 not started) |
| M5 Gameplay systems factory | 2026-12-18 | 51 new opt-in system modules (library 1.7.0, 108 modules); 45 qualified capabilities; pinned versions with per-game locks and drift; Gameplay tab in the Control Center; live Studio scenarios and an abuse pass | Conditionally approved |
| M4 VFX and animation factory | 2026-12-18 | 24 effect families with 3 quality profiles; 29 clips on 3 rigs; 18 object motions; 71 resources registered; 66 passed a Studio playtest | Conditionally approved |
| M3 Original audio factory | 2026-12-18 | 16 synthesis families, 112 original sounds, signal-level validation, byte-identical rebuilds, audio mixing with voice limits and crossfades, Audio tab | Conditionally approved |
| M2 3D asset and environment factory | 2026-12-17 | 23 configurable Blender families, 8 modular kits, material sets and style presets; per-resource semantics for retrieval | Approved |
| M1 Resource library and hardening | 2026-12-17 | Hybrid retrieval with a local embedding model; Docker sandbox for unapproved Luau tests; audio and texture resource kinds | Approved |

## V3: game quality

| Milestone | Date | Summary |
|---|---|---|
| M7 Complex games, benchmarking, stabilization | 2026-12-17 | Larger sample game, audit fixes, scoped permissions, negative tests for upload and evidence protections |
| M6 Self-expanding resource library | 2026-12-16 | Versioned library with trust and quarantine, cross-process locking, reuse counting |
| M5 Autonomous playtesting and balancing | 2026-12-16 | Balance simulation with player strategies, Playtest tab |
| M4 Visual quality and polish | 2026-12-16 | Capture sets, before/after comparison, bounded polish rounds |
| M3 Multi-genre development | 2026-12-16 | Genre profiles and capability mapping |
| M2 Game design intelligence | 2026-12-15 | Design contracts with a validator |
| M1 Advanced asset generation | 2026-12-15 | Asset families and artistic presets |

## V2: autonomy with control

| Milestone | Date | Summary |
|---|---|---|
| M6 Controlled self-improvement | 2026-12-15 | Candidate pipeline with re-verified evidence, protected categories, bound and reversible approvals (one improvement candidate still awaits the owner's approval) |
| M5 Gameplay and asset production | 2026-12-15 | Reusable gameplay and asset production |
| M4 Engine Control Center | 2026-12-15 | PySide6 desktop app over a service API |
| M3 Studio automation and gameplay QA | 2026-12-15 | Live Studio playtests, sync proof, multi-client tests, bounded repairs |
| M2 Multi-agent orchestration | 2026-12-15 | State manager, leases, worktrees, provider routing |
| M1 Foundation audit | 2026-12-15 | Architecture contract with enforced invariants |

## V1: foundation (2026-12-13 to 2026-12-14)

Objectives and constraints, development environment, knowledge management, engine foundation (agents, skills, orchestrator), Blender asset pipeline, gameplay library, quality control with self-repair, resource and execution controls.
