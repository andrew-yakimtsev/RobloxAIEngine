# System architecture

Roblox AI Engine runs locally on a Windows workstation. AI is used for creative and implementation work. Control decisions are made in deterministic code: what runs, in what order, with which permissions, and whether a result counts.

## Layers

| Layer | Responsibility | Technology |
|---|---|---|
| Supervisor | Plans milestones, operates Roblox Studio and Blender through automation interfaces, reports to the person | An interactive Claude Code session |
| Orchestrator | Builds the task graph, schedules tasks, takes checkpoints, enforces limits and gates, records usage | Python 3.11, standard library only |
| Runners | Do one task's work inside allowed paths and tools | Claude Code agents (headless), Codex CLI (disabled pending approval) |
| Quality control | Collects evidence by stage, each result tied to a source hash | Python, a Luau test harness running inside Studio |
| Libraries | Reusable Luau gameplay systems, 3D assets, audio, effects and animations | Luau, Blender, numpy, ffmpeg |
| Knowledge | Verified, reusable facts and project state | Markdown vault (Obsidian-compatible), JSON state |
| Control Center | Shows engine state and the resource library, starts background generation jobs, and passes operator intent to the engine service; holds no policy of its own | PySide6 desktop application |

```mermaid
flowchart TB
    subgraph Operator
        P((Person))
        CC[Control Center<br/>PySide6]
    end
    subgraph Engine["Engine core (deterministic)"]
        SVC[Engine service API]
        SM[State manager<br/>single writer]
        SCH[Scheduler]
        LEASE[Lease manager]
        GATE[Gates and checks]
        EVID[Evidence store<br/>source-hash bound]
    end
    subgraph Work["Agent work"]
        WT[Disposable worktrees]
        AG[AI runners]
    end
    subgraph Content["Content systems"]
        LIB[(Resource library)]
        FAC[Factories: assets, audio, VFX,<br/>animation, gameplay systems]
        KB[(Knowledge vault)]
    end
    subgraph Roblox["Roblox tooling"]
        ROJO[Rojo builds]
        STU[Studio playtests<br/>disposable places]
    end
    P --> CC --> SVC --> SM
    SM --> SCH --> AG
    SCH --> LEASE
    AG --> WT --> GATE
    GATE --> EVID
    FAC --> LIB
    AG <--> LIB
    AG --> KB
    GATE --> ROJO --> STU --> EVID
    EVID --> CC
```

## Data flow for one game

1. **Design.** A brief becomes a design contract: core loop, objectives, progression, economy targets, onboarding and performance budgets. A validator rejects contracts that are incomplete or inconsistent.
2. **Plan.** The planner maps the design to capabilities in the gameplay library and to library resources, then emits a task graph. Each task names its role, dependencies, allowed paths and required checks.
3. **Execute.** The scheduler runs ready tasks. Each agent works in its own worktree, starting from a checkpoint. A merge copies back only files that are inside the task's writable paths and unchanged since the snapshot.
4. **Gate.** Formatting, linting, strict type checking, unit tests and a reproducible build must pass. A failed, blocked or interrupted attempt is restored from its checkpoint.
5. **Verify in Studio.** The harness opens a disposable place, proves the place matches the source on disk, and plays the critical path with one or more clients. Results are ingested only with a matching nonce and source hash.
6. **Review and repair.** Failures become tracked repair tasks with bounded attempts. A repair counts only after a new Studio run verifies it.

## Local-first storage

All state lives in the repository and local caches: task state, evidence, the library registry and its content-addressed store, the knowledge vault and the usage logs. Nothing is uploaded automatically. A person performs Roblox uploads and publishing.

## Architectural invariants

The architecture is held in place by 35 documented invariants. Each is enforced in code and covered by a test. Examples:

- At most one engine run per game, and a configured maximum of agent processes.
- State files are never half-written, and concurrent writers never fail.
- Agents write only to game, knowledge and asset areas. Any other change stops the task for a person.
- Evidence counts only for the source hash it was produced on, and "pending" never counts as a pass.
- An agent's whole process tree ends on timeout, cancel or engine exit.
- Front ends change engine state only through the engine service.
- The GUI never shows invented results. Unavailable data is labelled unavailable.
- No front end records a person's decision, and a cancelled job never leaves a half-registered resource.

See [AI orchestration](ai-orchestration.md) and [resource lifecycle](resource-lifecycle.md) for the two most involved subsystems.
