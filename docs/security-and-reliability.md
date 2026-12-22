# Security and reliability

The engine runs AI agents with write access to a real codebase and controls desktop tools. The design assumes an agent can be wrong, can be misled by content it reads, or can try something outside its task. Boundaries are enforced in code and configuration, not in prompts alone.

## Security boundaries

```mermaid
flowchart TB
    subgraph Host["Local workstation"]
        subgraph Gated["Deterministic control"]
            ORCH[Orchestrator]
            POL[Permission and tool policy]
            HOOK[Git hooks]
        end
        subgraph Agents["Agent sandbox"]
            WT[Worktree per task]
            TOOLS[Allowlisted tools only]
        end
        DOCKER[Docker sandbox<br/>unapproved Luau tests]
        STUDIO[Studio: disposable places]
    end
    Person((Person)) -->|uploads, publishing,<br/>verdicts, approvals| Host
    Agents -. denied .-> Net[(Paid APIs, uploads,<br/>publishing, git push)]
    ORCH --> Agents
    POL --> Agents
```

| Threat | Control |
|---|---|
| Agent edits outside its task | Writable-path guard. A change outside the allowed paths stops the task for a person. Merges copy only allowed, unchanged files. |
| Unexpected spending | Paid generation tools, uploads and store inserts are denied in configuration. Agents run only on verified subscription sign-in, and API or base-URL overrides are refused. Usage limits pause work. |
| Code or data leaving the machine | Uploads, publishing and Open Cloud write calls are denied. A Git hook refuses pushes that do not come from the guarded publishing workflow. |
| Untrusted resources | Quarantine with no execution or preview. Static checks, then a person's authorization at a terminal. Docker sandbox for test runs. |
| Malicious or broken resources | One assurance layer over every library: static analysis that never executes resource content (Luau and Python analysers, credential, personal-data and prompt-injection scanners, binary format parsers), evidence-based certification levels bound to content hashes, and gates inside each library's own ingest, register, promote, install, release and discovery steps. Confirmed critical findings go into a central quarantine that every gate refuses, with library files held in separate storage (not operating-system isolation); lifting it needs a fresh revalidation and a person at a terminal. A looser policy file makes every gate refuse. |
| Uncontrolled library growth | A new resource stays in its own game until that game passes its checks with it. A policy with floors in code then promotes, holds or refuses it. Anything that touches player data, purchases, network, moderation or this computer needs a person at a terminal. Attempts are limited, and every decision is in a hash-chained ledger. |
| Forged approvals | Human verdicts are bound to content hashes and recorded only interactively. Approvals of self-improvement candidates are bound to the exact base and patch. |
| Prompt injection through project files | Agents treat file and tool content as data. Protected categories (instructions, security policy, authentication, orchestration) cannot be changed by the improvement pipeline. |
| Secrets in logs | Events, logs and QC records are redacted at write time. |
| Runaway processes | Windows job objects end an agent's whole process tree on timeout, cancel or exit. |
| Studio damage | QC refuses published places, holds an exclusive Studio lease, and proves the place matches the disk source. |

## Known limit

The controls above restrict what an agent may change and run. They are not isolation: an agent's reads are not limited to one game, and it runs as the local user. This is accepted for local development only, and must be closed before any distribution.

## Reliability

- **Atomic state.** Each writer uses its own temp file and a retried replace, so state files are never half-written.
- **Checkpoints.** Every task starts from a checkpoint. Failed or interrupted attempts are restored, and an interrupted merge is undone from its journal.
- **Leases.** Studio, Blender, the vault, configuration and path prefixes have one holder at a time, and stale leases expire.
- **Bounded loops.** Retries and repairs have explicit limits. Two unverified repair attempts on one failure stop the loop.
- **Readiness check.** Before any autonomous run, a doctor command checks authentication overrides, ownership, locks, interrupted tasks, usage limits and evidence freshness.

## Publishing safeguards for this repository

This showcase is produced by a separate publishing workflow. The private source repository is never mirrored:

- Only files on an explicit allowlist, and only from a dedicated staging area, can be published.
- Every file is scanned for credentials, personal data, absolute paths, proprietary markers and verbatim copies of private source. Images have their metadata stripped and must match a reviewed version.
- The public repository has its own history. Before each push, the publisher checks that no public commit exists in the private repository.
- Pushes are refused unless the destination, visibility, fast-forward state and policy approval all check out. Any finding blocks the publication.
