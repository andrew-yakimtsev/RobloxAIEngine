# Development process

## Roles

- **Owner (the author):** sets objectives, constraints and milestone scope; defines acceptance criteria before implementation; reviews results; approves milestones; performs every action reserved for a person (uploads, publishing, listening and visual verdicts, published-place tests).
- **AI coding agents:** implement within the owner's brief and the project's standing rules, run the gates, and report results from command output.
- **Engine agents:** the engine's own specialist roles, which build games under the orchestrator's control.

The project is AI-assisted. Most code was written by AI agents under the owner's direction. Its design, scope, acceptance criteria and validation are the owner's.

## Milestone cycle

```mermaid
flowchart LR
    B[Owner's brief] --> I[Inspect and measure<br/>the baseline]
    I --> C[Write acceptance criteria<br/>before implementation]
    C --> D[Implement]
    D --> V[Run every gate,<br/>live Studio evidence]
    V --> R[Independent review<br/>and fixes]
    R --> Rep[Report: met, not met,<br/>open human items]
    Rep --> A{Owner decides}
    A -- approved --> N[Stop at boundary]
    A -- conditional --> N
    N --> B
```

- Work stays inside the current milestone. The next one starts only on the owner's instruction.
- Every figure in a report comes from a command, not from reading output.
- Troubleshooting is bounded: three attempts or five minutes per issue, then the issue is documented.
- Milestones end with a handoff document, and a tag when the owner asks for one, so a fresh session can resume without rereading everything.

## Knowledge and context

Reusable, verified facts go into a markdown knowledge vault. Sessions retrieve only the notes a task needs, which keeps context small and token use low. Personal preferences are kept out of shared project knowledge.

## Version control and this showcase

- The engine source lives in a private repository. Commits are made for completed, validated work, with messages that explain why.
- This public repository is maintained separately. Documentation is written in a staging area, validated by an automated publishing pipeline (allowlist, secret and personal-data scanning, proprietary-content markers, verbatim-copy detection, image metadata stripping, history isolation) and committed with its own history.
- The publishing policy itself, the first publication and any formal release need the owner's explicit approval. Routine documentation updates within the approved policy are published after the same automated checks.
