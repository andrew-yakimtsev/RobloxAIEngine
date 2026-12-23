# Roblox AI Engine

An independently developed, local-first platform that builds, tests and improves Roblox games with AI agents. A deterministic Python orchestrator plans the work, runs AI agents inside strict boundaries, and accepts nothing as done until automated checks and live Roblox Studio playtests have produced evidence for it.

This repository is a **technical portfolio**. It documents the architecture, engineering decisions, validation results and progress. The engine's source code is private.

![Engine Control Center: visual quality review with before/after captures](screenshots/control-center-visual-review.png)

## What it does

- **Turns a game brief into a playable Roblox game.** A structured game design becomes a task graph. Specialist agents for gameplay, world, UI, audio and art work through it. Each result is gated by formatting, linting, type checks, unit tests and a Studio playtest.
- **Reuses before it generates.** A versioned resource library with hybrid (lexical and local-embedding) retrieval finds existing modules, assets and sounds before anything new is made.
- **Grows its library from working games.** A new module stays in the game it was made for until that game passes its checks with it. A policy then shares it, asks a person, or refuses.
- **Produces original content deterministically.** Parameterised, seeded generators create 3D assets (headless Blender), sound effects and music, visual effects and animations. Audio recipes rebuild byte-identical files; 3D recipes rebuild the same geometry fingerprint.
- **Tests games the way players meet them.** Live Studio sessions with one or two clients, device emulation, abuse probes against every remote, balance simulation, and visual before/after comparison.
- **Keeps people in charge.** Uploads, publishing, listening and visual verdicts, and milestone approvals are reserved for a person. The engine records them as pending and never fills them in itself.

## Development milestones

| Version | Focus | Status |
|---|---|---|
| V1 (12 phases) | Environment, orchestrator, Blender pipeline, gameplay library, quality control | Complete |
| V2 (M1 to M6) | Multi-agent orchestration, Studio playtests, Control Center, controlled self-improvement | Implemented; one self-improvement candidate awaits the owner's approval |
| V3 (M1 to M7) | Game design intelligence, genres, visual polish, playtesting and balance, reusable library | Complete; some human sign-offs on sample games are open |
| V4 M1, M2 | Resource library with hybrid retrieval; 3D asset factory | Approved |
| V4 M3 to M5 | Audio, VFX and animation, gameplay systems factories | Conditionally approved: automated work accepted, listed human checks open |
| V4 M7 | UI/UX factory | Approved for development progression only; manual checks open |
| V4 M8 | Resource validation, security and QA | Conditionally approved for development progression only; documented gaps |
| V4 M9 | Self-expansion and resource reuse | Conditionally approved for development progression only; documented gaps |
| V4 M10 | Control Center integration of the resource library | Conditionally approved for development progression only; documented gaps |
| V4 M11 | End-to-end benchmarks and verification | Conditionally approved for development progression only; V4 is **not certified** and not production-ready |
| V5 M1 | Product audit and consumer experience architecture | Conditionally approved for development progression only |
| V5 M2 | Design system and application shell | Conditionally approved for development progression only; the owner's visual review and a screen reader check are open |
| V5 M3 | Home and game management | Implemented with documented limitations; conditionally approved for development progression only; the owner's review is open |
| V5 M4A | Natural-language game creation | Implemented with documented limitations; tested with a simulated AI only; the owner's decision is open |
| V4 M6 | Scope not set | **Not started**, deferred by the owner |

V4 development is concluded, with documented gaps and open verification. V5 (consumer experience and product redesign) has an audit, an architecture, an application shell with a design system, finished Home and My Games pages, and a page that leads from an idea over a plan to a built game. That page has been tested with a simulated AI only. The other new pages are transitional, and the owner has not reviewed the look yet.

Dates and details are in the [changelog](CHANGELOG.md).

## Current status (December 2026)

This table covers implemented work, and says what is still unverified. Nothing here has been released as a product.

| Area | Status |
|---|---|
| Orchestration, quality control, knowledge system | Implemented and verified (unit tests, live runs) |
| Control Center | Implemented; run views verified in live runs, resource library pages verified by automated tests only; **awaiting the owner's review on a real screen**; **conditionally approved for development progression only** |
| Consumer shell and design system (V5 M2) | Implemented; verified by automated tests; **awaiting the owner's visual review**; **conditionally approved for development progression only** |
| Home and game management (V5 M3) | Implemented; verified by automated tests on disposable projects; **awaiting the owner's review**, including the opening in Roblox Studio |
| Natural-language game creation (V5 M4A) | Implemented; verified by automated tests with a simulated AI, including stop, retry and recovery after a crash; **no live AI has made a game through this page yet**, and no person has reviewed it |
| Resource library and hybrid retrieval | Implemented and verified; retrieval top-1 accuracy is below target (79.5 % vs 85 %) |
| 3D asset factory | Implemented and verified by automated gates; native Studio import of the latest batch awaits a person |
| Original audio factory | Implemented and verified by automated signal checks; **awaiting human listening review**; nothing uploaded |
| VFX and animation factory | Implemented; 66 of 71 resources passed a live Studio playtest; **awaiting human visual review** |
| Gameplay systems factory | Implemented; 41 of 45 capabilities qualified as production; 4 remain foundations pending cross-server tests |
| UI/UX factory | Implemented; 20 components, 7 themes, 5 genre templates with 0 high audit findings on 12 simulated device profiles; **awaiting human visual review and device testing** |
| Resource validation and security | Implemented; 717 resources evaluated, levels set from evidence, 5 production-ready; **conditionally approved for development progression only** |
| Self-expansion and reuse | Implemented and tested on three small fixture games built for the purpose; one module written by a live agent is now used by two test games that passed their Studio checks; too few to state a success rate; **conditionally approved for development progression only** |

The full matrix, with evidence for each line, is in [docs/capabilities.md](docs/capabilities.md).

### Known security limit

Agents' file changes are restricted, but their reads are not limited to one game, and there is no operating-system isolation around them. That is acceptable for local development by the owner. It must be closed before the engine is given to anyone else.

### Planned, not built

- V4 M6, once the owner sets its scope.
- Retrieval top-1 accuracy at the 85 % target.
- Cross-server saves and trading, verified in a published test place.
- The second agent runner (Codex), which exists but stays disabled until it is approved.

## Verified achievements

| Result | Measured |
|---|---|
| Invalid calls against every remote of the gameplay systems lab | 3,165 calls on 39 remotes: 0 state changes, 0 server errors |
| Single-player Studio scenarios for the gameplay systems | 36 of 36 expectations passed |
| Visual effect families played and cleaned up in Studio | 24 of 24, with nothing left behind |
| Original sounds passing every signal check | 112 of 112 |
| Correct resource in the top five results, on a blind query set | 98.1 % |
| Resources evaluated by the assurance layer | 717, with no blocking finding |
| Needs met from the library across three overlapping fixture games | 13 of 19 (a demonstration, not a field rate) |
| UI layout solve time (offline test runtime, not Roblox) | 0.11 ms median, 0.32 ms at the 95th percentile |

One result went the other way: the two-player Studio run met all 48 gameplay expectations but **failed its performance check**, and stays recorded as failed until a clean rerun. Conditions and limits for every figure are in the [benchmarks](benchmarks/README.md).

## Architecture at a glance

```mermaid
flowchart LR
    Brief[Game brief] --> Design[Design contract]
    Design --> Planner[Deterministic planner]
    Planner --> Orchestrator
    subgraph Engine["Engine (Python, no AI in the control path)"]
        Orchestrator --> Scheduler
        Scheduler --> Gates[Deterministic gates]
        Gates --> QC[Quality control and evidence]
    end
    Scheduler -->|one bounded task| Agents[AI agents in isolated worktrees]
    Agents -->|changes inside allowed paths| Gates
    Library[(Resource library)] <--> Agents
    Factories[Asset, audio, VFX, animation, gameplay and UI factories] --> Library
    QC --> Studio[Roblox Studio playtests]
    QC --> CC[Control Center]
    Human((Person)) -->|approvals, verdicts, publishing| CC
```

More detail: [system architecture](architecture/system-architecture.md), [AI orchestration](architecture/ai-orchestration.md), [resource lifecycle](architecture/resource-lifecycle.md).

## Technology

Python 3.11 (standard library engine), PySide6, Luau (strict mode) with Rojo, StyLua, Selene, luau-lsp and Lune, headless Blender, numpy with a local CPU embedding model, ffmpeg, Docker for sandboxed test runs, Roblox Studio automation, Claude Code and Codex as agent runners, Git. See [docs/technology-stack.md](docs/technology-stack.md).

## Selected engineering challenges

- **Trusting AI output.** No agent result counts until its structured result line, the task's deterministic checks and source-hash-bound evidence agree. See [engineering decisions](docs/engineering-decisions.md).
- **Evidence that cannot go stale silently.** Every quality result is tied to the hash of the source it ran on. Changing a library module marks every dependent game's Studio evidence as stale until it is rerun.
- **Parallel agents without corrupted state.** One state manager, file leases with expiry, disposable worktrees with journalled merges, and process-tree cleanup through Windows job objects.
- **Reproducible creative output.** Generators are seeded and parameterised. Rebuilds are compared by file bytes or geometry fingerprint, and near-duplicates are folded together by structural similarity.
- **Human gates that code cannot forge.** Verdicts are bound to content hashes and recorded only at an interactive terminal. Forged or stale approvals are rejected and tested.

## Validation

[docs/testing-and-validation.md](docs/testing-and-validation.md) describes the gates: unit tests in Python and Luau, live Studio playtests, abuse probes, and balance and visual checks. [benchmarks/README.md](benchmarks/README.md) lists measured results with their conditions and limits. Figures in this repository come from recorded command output. Unverified or failed results are reported as such.

## Screenshots

| | |
|---|---|
| ![Playtest page](screenshots/control-center-playtest.png) | ![Tower-defense prototype in a Studio playtest](screenshots/defense-prototype-playtest.jpg) |
| Control Center: playtest results, performance and balance findings. The run shown is recorded as failed. | A generated tower-defense prototype during an automated Studio playtest |

![Control Center: 3D assets with stored renders, status and details](screenshots/control-center-resources.png)

*Browsing the resource library (V4 M10). Images are stored renders of real library assets; a resource without an image says so.*

![Control Center overview: totals, checks, open human decisions, reuse and storage](screenshots/control-center-overview.png)

*The overview page. Every figure is computed from engine records, including the 220 decisions still waiting for a person.*

![HUD before and after an automated polish round](screenshots/hud-before-after.png)

*A clicker prototype before and after a bounded, automated polish round (V3, December 2026).*

## How it is built

This is an AI-assisted engineering project. I define the architecture, requirements and acceptance criteria. AI coding agents implement under that direction. Every milestone is checked against deterministic gates and live evidence, and I approve it before the next one starts. The process, including how this showcase is published, is described in [docs/development-process.md](docs/development-process.md).

## Roadmap and history

- [ROADMAP.md](ROADMAP.md): open verification work and what comes next.
- [CHANGELOG.md](CHANGELOG.md): milestone history.
- [SECURITY.md](SECURITY.md) and [docs/security-and-reliability.md](docs/security-and-reliability.md): security boundaries and reliability design.

## Ownership and source availability

Roblox AI Engine is an independent personal project. It is not affiliated with, sponsored by or endorsed by Roblox Corporation, Anthropic, OpenAI or any other company. Product names are used only to describe the tools the engine works with.

Copyright © 2026 the project author. All rights reserved. The engine's source code is not published. The documentation and images in this repository are shared for evaluation and may not be redistributed or reused without permission. No open-source license is granted.
