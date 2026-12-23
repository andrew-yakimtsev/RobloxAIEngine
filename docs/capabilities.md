# Capabilities and verification status

Each capability is in one of four states:

- **Verified:** implemented, covered by automated tests, and exercised live where that applies.
- **Awaiting human verification:** implemented and automatically checked, but it needs a person's check (listening, visual review, upload, sign-off) that has not happened yet.
- **Under development / open:** known gaps or failed checks that still need work.
- **Planned:** not started.

Status as of 2026-12-23, after V5 Milestone 4A. V4 is not certified and not production-ready.

## Engine and tooling

| Capability | Status | Evidence |
|---|---|---|
| Task-graph orchestration with checkpoints, restore and recovery | Verified | Unit tests; live runs on training games |
| Multi-agent scheduling: single-writer state, leases, worktrees, process-tree cleanup | Verified | Concurrency and multi-agent tests; live cancel |
| Provider routing and subscription-only execution | Verified | Unit tests; live sign-in check |
| Codex as a second agent runner | Implemented, **disabled** pending the owner's enablement approval | Bounded smoke test in a disposable copy |
| Engine Control Center (desktop) | Verified by automated tests; **the V4 M10 pages, the V5 shell, Home and My Games, and New Game await the owner's in-person review** | 222 desktop tests; screenshots |
| Game creation from an idea (desktop) | Verified by automated tests with a simulated AI; **no live run through the page yet** | 80 engine tests and 62 desktop tests |
| Project management: create, rename, duplicate, archive, restore, delete with undo | Verified by automated tests on disposable projects; opening in Roblox Studio awaits a person | Service checks every action; refused while a run is active |
| Knowledge vault with capture and retrieval | Verified | Checker and tests |
| Controlled self-improvement pipeline | Verified on real data; one candidate awaits the owner's approval | Pipeline demonstration and tests |

## Game development

| Capability | Status | Evidence |
|---|---|---|
| Design contracts with validation | Verified | Validator tests |
| Multi-genre planning (9 genre profiles, 63 planner capabilities, no gaps) | Verified | Genre check |
| Studio playtests: single and multi-client, device emulation | Verified | Live Studio runs |
| Automated visual polish with before/after measurement | Verified | Capture sets and comparisons (screenshots) |
| Balance simulation with tuning recommendations (never auto-applied) | Verified | Simulation tests |
| Studio evidence for older genre prototypes | Rerun in V4 M11; current | Live Studio runs |
| Building a game with live agents through the normal workflow | Shown on two small games; **the operator intervened, and a person still has to play both** | See benchmarks |

## Resource library and factories

| Capability | Status | Evidence |
|---|---|---|
| Versioned resource library with trust, quarantine and validators | Verified | Library audit, negative tests |
| Hybrid retrieval and reuse decisions | Verified; **top-1 accuracy below target** | Blind benchmark (see benchmarks) |
| 3D asset factory (23 families, 163 factory assets) | Verified by automated gates | Build reports |
| Native Studio import of the latest asset batch | **Awaiting human verification** | Import instructions prepared |
| Original audio factory (112 sounds) | Signal checks verified; **awaiting human listening review**; nothing uploaded | Inventory report |
| VFX factory (24 families) | 24 of 24 families played and cleaned up in Studio; **awaiting human visual review** | Live Studio evidence |
| Animation factory (29 clips, 18 object motions) | Object motions and biped clips played live; 5 creature clips wait for skinned-rig imports; clips need uploads | Live Studio evidence |
| Gameplay systems: 41 production capabilities | Verified in Lune tests and live Studio scenarios | 226 Lune tests; systems lab |
| Gameplay systems: trading, checksummed saves, save retry, player lifecycle | **Foundation only**: verified with test doubles and one server; cross-server checks need a published test place | Tests; pending human item |
| UI/UX factory: design system, 20 components, layout solver, audit, gamepad focus | Verified in Lune tests (every template on 10 simulated screen sizes, at standard and 150 % text with high contrast: 0 high findings; 0 medium at standard text). Studio runs passed at desktop size and three emulated device sizes | 250 Lune tests; Studio probe |
| UI resources (7 themes, 5 templates, 20 component definitions) | **Preview-only: awaiting human visual review**; layouts not yet tried on real devices; the Roblox runtime passed its Studio run and stays a foundation until then | Previews and audit report |
| Two-player Studio performance check for the systems lab | **Open:** every expectation passed, but the performance check failed (one 5008 ms server frame); a clean rerun is required | Recorded as failed |

## Resource validation and security (V4 M8)

| Capability | Status | Evidence |
|---|---|---|
| Static validation of every resource kind, without executing content | Verified | 19 validators; 717 resources evaluated |
| Certification levels bound to content, with automatic invalidation | Verified | 90 assurance tests with synthetic attack samples |
| Central quarantine that every library gate refuses | Verified; **not operating-system isolation** | Tests including interrupted moves |
| Deterministic repair with revalidation and rollback | Verified | Remediation tests |
| AI-assisted repair | Implemented; **tested with simulated providers only** | No live model run yet |
| Container isolation for unapproved Luau | Verified; rerun in V4 M11 | 14 container tests, none skipped |
| Isolation of AI agents | **Open:** file changes are restricted, but reads are not limited to one game and no operating-system boundary exists. Required before any distribution | Listed as a release blocker |
| Test coverage of gameplay modules | **Open:** 21 modules have no passing test evidence, which also holds 157 models at experimental | Certificates |
| Behaviour monitoring while code runs | **Partial:** time, memory and process limits only | Listed as an open gap |
| Commercial licence terms for resources | **Awaiting the owner's decision**; no resource is marked eligible | Licensing review |

Certification results: 5 production-ready, 473 validated, 9 foundation, 226 experimental, 4 quarantined.

## Self-expansion and reuse (V4 M9)

| Capability | Status | Evidence |
|---|---|---|
| Library-first answers to a game's needs, with work orders for missing parts | Verified on fixture games | 3 games, 19 needs: 13 reused, 6 newly made |
| Policy-based promotion after the game passes its checks | Verified | 6 automatic, 1 held for a person; failed and duplicate candidates refused |
| Extraction from a finished game with provenance | Verified for self-contained Luau modules only | 1 module extracted; other kinds go through their own library |
| Rollback, holds for breaking versions, attempt limits | Verified in unit tests | Not needed in the demonstration |
| Verified knowledge kept apart from hypotheses; contradiction check | Verified; compares only notes that state explicit claims | Unit tests |
| Effect of library growth on older searches | Measured; improved, but look-alikes still displace some answers. **Open:** no blind result since the change | Growth benchmark |
| Reuse in agent-built games | One module written for the first test game was reused by the second. Too few to state a rate | V4 M11 |
| Live agent run of the new promotion route; Studio run of the new modules | Verified once | V4 M11 |

## Control Center resource library (V4 M10)

| Capability | Status | Evidence |
|---|---|---|
| Browse, search, filter and inspect every resource category | Verified by automated tests on the real library | 717 registered resources in 11 categories, plus 61 shared configurations |
| Previews from stored data | Verified for renders, textures, waveforms, pose sheets, object motion, UI sheets, code and notes. **Not available:** interactive 3D, effects outside Studio | Desktop tests |
| Audible playback | **Unverified:** tests stop at the playback call | Awaits the owner's review |
| Background generation jobs with cancel and retry | Verified for 3D assets in real builds; interface and library-needs jobs run once each in a disposable copy | 4 assets built in a disposable copy, one cancelled and retried |
| Guarded deletion, deprecation and archiving | Verified in tests. Archiving hides a resource but **doesn't stop its reuse** | Management tests |
| Decisions reserved for a person | The app opens a terminal and records nothing itself; **completing a decision there is unverified** | Awaits the owner's review |

## Planned

- The deferred V4 Milestone 6 (scope set by the owner).
- Raising retrieval top-1 accuracy to the 85 % target.
- Cross-server persistence verification in a published test place, operated by a person.
