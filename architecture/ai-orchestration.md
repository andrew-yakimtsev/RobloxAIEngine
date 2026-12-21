# AI orchestration

The orchestrator treats AI agents as untrusted workers that can be productive. It decides what they may do and checks what they did. It does not rely on their own reports.

## Roles

Specialist roles each have a narrow tool set and scope: game director (design contract), gameplay engineer, world designer, UI designer, audio designer, art director, asset designer and QA engineer. Role permissions are configuration, so a role cannot widen its own access.

## Task lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running: dependencies done, slot and leases acquired
    running --> done: result line + deterministic checks pass
    running --> failed: checks fail (restored from checkpoint)
    running --> blocked: change outside allowed paths
    running --> paused: usage limit reached (work kept)
    running --> cancelled: operator cancel (process tree ended)
    failed --> pending: bounded retry
    pending --> deferred: required provider unavailable
    running --> awaiting_approval: proposal needs a person
    awaiting_approval --> pending: approved
    done --> [*]
```

## Controls

| Concern | Mechanism |
|---|---|
| Concurrency | One state manager writes task state; other processes queue commands to it. Studio, Blender, the vault and path prefixes are held through leases that expire when stale. |
| Isolation | Parallel agents work in disposable worktrees. Merges copy only allowed, unchanged files, with a journal so an interrupted merge can be undone. |
| Process control | Each agent's process tree runs in a Windows job object and is terminated as a unit. |
| Provider routing | An unavailable provider is never launched. Tasks reroute, or defer when they need that provider or independence from the task's author. |
| Cost | Agents run only on a verified subscription sign-in, with no API or base-URL overrides. A usage limit pauses work and keeps it. Paid overage stops the agent at once. |
| Communication | Agents never converse directly. Messages are bounded, proposals go one level deep behind approval, and reviews are read-only. |
| Logging | Events and logs are redacted before they are written (keys, tokens, emails, home paths). |
| Bounded loops | Every test, fix or retry loop has an iteration or time limit and stops with a report. |

## Reuse before generation

Before a task generates new content, the planner and agents query the resource library. A reuse decision is one of: reuse as is, adapt, or generate new. The decision is checked against trust and validation gates, so an unverified or preview-only resource is never offered as proven. Reuse is counted only when the reused resource appears in shipped game code, not in test fixtures.

## Controlled self-improvement

The engine can propose improvements to itself from accumulated failures and benchmarks. A proposal is a candidate, not a change:

- It runs only in a worktree of a fixed base, with no credentials and a throwaway home directory.
- Its evidence is re-verified by the pipeline. Code and configuration changes also need passing tests and no benchmark regression.
- Changes to instructions, security policy, authentication or orchestration are rejected by category, judged from the files the candidate touches rather than its label.
- Integration needs a person's approval at an interactive terminal. The approval is bound to the exact base, patch and candidate, and integration is reversible.

## Knowledge capture

After verified work, reusable facts (solutions, gotchas, decisions, measured results) go into a markdown knowledge vault with a defined note format. Agents retrieve only the notes a task needs, which keeps context and token use small. A checker keeps private identifiers and personal preferences out of shared knowledge.
