# Roadmap

Updated 2026-12-22. The owner decides the scope of each milestone, and nothing starts before that decision.

## Open verification work

| Item | Why it is open | Who |
|---|---|---|
| Listening review of 112 original sounds | Production use needs a person's listening verdict | Owner |
| Visual review of 24 effects, 29 clips and 18 object motions | Production use needs a person's visual verdict | Owner |
| Animation and audio uploads | The engine never uploads; asset ids are recorded after a person uploads | Owner |
| Native Studio import of the latest 3D asset batch | Studio's importer is operated by a person | Owner |
| Cross-server persistence and trading | Needs a published test place | Owner, then automated checks |
| Visual review of 7 UI themes, 20 components and 5 templates | Production use needs a person's visual verdict | Owner |
| UI on real phones, tablets and gamepads | Studio evidence covers a desktop window and emulated devices | Owner |
| In-person review of the Control Center: visible screen, audio playback, approval console | Automated tests drove the window off screen | Owner |
| Clean two-player systems-lab rerun | The last run failed its performance check | Automated, in a quiet Studio |

## Next

- **V4 Milestone 8 (resource validation, security and QA):** implemented with documented gaps; conditionally approved for development progression only, not for production or commercial distribution.
- **V4 Milestone 9 (self-expansion and resource reuse):** implemented with documented gaps; conditionally approved for development progression only, not for production. Still open: a blind discovery test and more live runs.
- **V4 Milestone 10 (Control Center integration):** implemented with documented gaps; conditionally approved for development progression only, not for production. Known limits: no interactive 3D view, no effects preview outside Studio, and archiving hides a resource without stopping its reuse.
- **V4 Milestone 11 (benchmarks and verification):** conditionally approved for development progression only. V4 development is concluded but not certified: Milestone 6 has not started and human reviews are open.
- **V5 (consumer experience and product redesign):** in progress. Milestone 1 (audit and architecture) is conditionally approved for development progression only; the owner's design review is open. Milestone 2 (design system and application shell) is implemented with documented limitations and conditionally approved for development progression only; the visual review is open. Milestone 3 (home and game management) is implemented with documented limitations and conditionally approved for development progression only; the owner's review and the check in Roblox Studio are open. Milestone 4A (creating games in natural language) is implemented with documented limitations and tested with a simulated AI only; the owner's decision, a live run and a person's first use are open. Milestones 4B to 9 have not started: game workspace; AI assistant and progress; asset library; settings and onboarding; performance and accessibility; final polish and certification.
- **Agent isolation:** limit agents to the authorized game folder and add an operating-system boundary. Required before any distribution.
- **V4 Milestone 6:** intentionally deferred by the owner; scope pending the owner's brief.
- **Retrieval accuracy:** raise top-1 from 79.5 % to the 85 % target on a fresh blind set.
- **Foundation capabilities:** promote trading, checksummed saves, save retry and player lifecycle only after recorded cross-server results.
- **Second agent runner:** enable Codex after the owner approves collaboration validation.

## Done

See [CHANGELOG.md](CHANGELOG.md).
