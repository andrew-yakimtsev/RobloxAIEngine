# Technology stack

| Area | Technology | Why |
|---|---|---|
| Engine core | Python 3.11, standard library only | No dependency drift in the control path; easy to audit |
| Retrieval | numpy, a pinned local embedding model (bge-small-en-v1.5, CPU), in a separate hash-pinned virtual environment | Semantic search with no cloud calls or per-query cost |
| Desktop app | PySide6 (Qt) | Native Windows UI, testable offscreen |
| Game code | Luau in strict mode; Rojo projects on disk are the source of truth | Reviewable text sources; Studio places are build outputs |
| Luau quality | StyLua (format), Selene (lint), luau-lsp (types), Lune (unit tests) | The same gates run for agents and for people |
| Toolchain management | Rokit | Pinned tool versions per project |
| 3D content | Blender, run headless from parameterised Python generators; GLB export | Deterministic, revisioned builds |
| Audio | numpy synthesis; ffmpeg for FLAC masters and Ogg Vorbis exports | Original, reproducible sound with no licensing questions |
| Sandboxing | Docker for unapproved Luau test runs; Windows job objects for process trees | Untrusted code never runs on the host unchecked |
| Roblox integration | Roblox Studio automation through its MCP server; Studio's local import | Live playtests in disposable places; no automatic uploads |
| AI agents | Claude Code (supervisor and headless agents); Codex CLI (second runner, disabled pending approval) | Subscription-based, with a fixed monthly cost |
| Knowledge | Markdown vault (Obsidian-compatible) with a note checker | Plain files that both people and agents can use |
| Version control | Git, with local hooks that guard pushes; a separate public showcase repository | Private source, sanitized public portfolio |

## Constraints that shaped the stack

- **Fixed AI budget.** Two subscriptions and nothing else: no paid APIs, no usage overages, no paid generation tools. That is why the engine prefers deterministic scripts over AI calls, and why content generators are procedural.
- **Windows workstation.** Process control uses Windows job objects, and long-running tools such as Blender run headless in the background.
- **Free and open-source tooling first.** Native features are preferred over plugins. Two token-optimization tools were benchmarked and rejected because they did not improve results.
