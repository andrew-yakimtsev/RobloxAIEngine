# Testing and validation

"Done" means every gate passes. The gates are deterministic. AI judgments are recorded separately, labelled as observations, and never count as a pass on their own.

## Gate stack

```mermaid
flowchart LR
    A[Format<br/>StyLua] --> B[Lint<br/>Selene] --> C[Types<br/>luau-lsp strict] --> D[Unit tests<br/>Lune / Python] --> E[Build<br/>Rojo] --> F[Studio playtest<br/>harness] --> G[Visual and<br/>balance checks] --> H{Human items<br/>open?}
    H -- yes --> I[Conditionally approved]
    H -- no --> J[Approved]
```

## Suites

| Suite | Scope | Recorded size |
|---|---|---|
| Engine unit tests (Python) | Orchestrator, state, scheduler, QC, library, factories, self-improvement, security guards | 889 tests at V5 M3: 875 passed, 13 container tests skipped because Docker wasn't running (all passed at V4 M11), 1 expected failure for a known defect planned for V5 M4 |
| Desktop tests (PySide6, offscreen) | Control Center panels, resource library, background jobs, live-run policy, fixture guards, design system, application shell, home and game management | 158 |
| Gameplay library tests (Lune) | 127 Luau modules, including negative and configuration tests; 21 modules have no passing test evidence yet | 250 tests at V4 M11 |
| Game unit tests | Per-game logic, for example 316 in the largest sample game | Per game |
| Environment check | Toolchain versions plus every suite above | 28 checks, about 15 minutes |

## Live Studio verification

- **Sync proof.** Before a playtest counts, the harness proves the opened place matches the source on disk by comparing script fingerprints. A mismatch fails the stage.
- **Disposable places only.** QC refuses to run in a published place, and one QC session holds Studio at a time.
- **Multi-client.** Two-player sessions drive input in each player's window and check shared state, cleanup and reconnects.
- **Abuse probes.** Every remote is called with invalid input. In V4 M5, 3,165 calls across 39 remotes changed no state and raised no server errors.
- **Performance.** Server heartbeat and client frame times, memory and soak growth are measured against budgets. A failed budget is recorded as failed even when every gameplay expectation passed.

## Evidence rules

- Each result carries a kind (automated, AI judgment, or human) and a status (pass, fail, pending, or not applicable).
- A result counts only for the source hash it was produced on. Changing a shared library module marks dependent games' Studio evidence as stale.
- Benchmarks label every figure as measured, derived, estimated or unavailable. Unavailable figures carry no value.
- Human items (listening, visual review, uploads, published-place tests) are tracked separately and are never marked done by automation.

## Regression fixtures

A training game serves as the regression fixture. Its deterministic counts are asserted in tests, and a change that alters them must do so deliberately. A deliberately broken obstacle course checks that the reachability analysis reports impossible jumps only with geometric proof and a failed play trial.
