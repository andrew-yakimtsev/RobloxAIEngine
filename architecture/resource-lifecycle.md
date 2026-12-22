# Resource lifecycle

The resource library holds every reusable building block: Luau modules, 3D assets, original audio, visual effects, animation clips, object motions and design playbooks. Each resource is versioned, hashed and carries its provenance and validation evidence.

## States and gates

```mermaid
flowchart LR
    G[Generated or imported] --> Q{Trusted source?}
    Q -- no --> QU[Quarantined<br/>no execution, no preview]
    QU -->|person authorizes| UV
    Q -- yes --> UV[Unverified]
    UV -->|static checks, tests,<br/>validators pass| V[Validated]
    V -->|media without a<br/>person's verdict| PO[Preview-only]
    PO -->|verdict bound to<br/>content hash| PR[Production]
    V -->|code and data| PR
    PR -->|superseded| D[Deprecated]
```

- **Validators by kind.** Luau modules: strict typing, a security pattern scan, formatting, linting, unit tests and optionally a Studio runtime check. Audio: decode, format, true peak, clipping, DC offset, silence, loudness, size and loop seams. 3D assets: Roblox limits, degenerate triangles, UVs, textures, rigs and duplicates.
- **Preview-only media.** Original audio needs a person's listening verdict. Effects, clips and motions need a visual verdict, and an animation clip also needs an uploaded asset id. Until then, installation refuses them and retrieval never offers them as proven.
- **Verdicts cannot be forged.** A verdict is bound to the content hash and recorded only through an interactive review. Evidence that claims a verdict through any other route is rejected.
- **Untrusted code.** Code from an untrusted source runs only after static checks pass and a person authorizes it at a terminal. Unapproved Luau tests can run in a Docker sandbox.

## Assurance layer

Since V4 M8, one assurance layer sits over every library. It gives each resource a certificate: quarantined, restricted, unverified, experimental, foundation, validated or production-ready.

- The level comes only from evidence bound to the exact content. A changed file or dependency makes the certificate stale.
- A resource cannot rank above what its dependencies allow.
- The libraries call the gates inside their own import, promotion, installation and release steps, so choosing another entry point does not skip them.
- Licensing is a separate axis and never changes the technical level.

## Growth from finished games

Since V4 M9, the library grows only through games that work.

```mermaid
flowchart LR
    N[Need in a game's spec] --> S{In the library?}
    S -- yes --> I[Install and pin]
    S -- near match --> C[Read and confirm] --> I
    S -- no --> W[Work order] --> V[Validate, scoped to this game] --> I
    I --> G{Game passes its checks<br/>and uses it?}
    G -- yes --> P{Promotion policy}
    G -- no --> K[Stays in this game]
    P -- routine --> L[Shared library]
    P -- sensitive --> H((Person decides))
    P -- not eligible --> K
```

- The workflow calls no AI model. Missing parts become written work orders.
- A game's own code is private by default. Nothing is extracted until its owner opens it.
- A shared version can be withdrawn. Games that pinned it keep their copy.

## Versioning in the gameplay library

The gameplay library (127 Luau modules at version 1.9.2) uses pinned versions:

- Every module carries a release hash. Changing a module's source without a version bump fails the library check.
- Each game has a lock file. A released change shows as drift until the game is explicitly upgraded, so library work never silently changes a shipped game.
- Each capability has a maturity level. "Production" needs recorded evidence. "Foundation" capabilities (currently 4 of 45) are never presented as production-ready.

## Retrieval

Retrieval combines lexical ranking with a local embedding model (bge-small-en-v1.5, MIT licence, CPU) behind the same trust and validation gates. It is measured on frozen query sets, and since V4 M9 also on the growing library with synthetic look-alikes added. The V4 M9 change has no blind result yet. See [benchmarks](../benchmarks/README.md) for the latest results, including the target that is not yet met.

## Content factories

| Factory | What it produces | Determinism |
|---|---|---|
| 3D assets | 23 configurable generator families, 8 modular kits, 31 material sets on 27 procedural patterns, 7 style presets; 208 catalogued assets (163 from the factory) | Headless Blender builds with content-addressed revisions; editable source files kept |
| Audio | 16 synthesis families, 112 presets, 112 original sounds across 14 categories | A recipe rebuilds byte-identical PCM and encoded files |
| VFX | 24 effect families, 74 presets, 3 quality profiles (high, medium, mobile) | Catalog-driven, with budgets checked under stress |
| Animation | 29 clips on 3 rig configurations, 18 object motions in 7 families | Baked in Blender from parameters |
| Gameplay systems | 45 qualified capabilities across core, combat, progression, economy, multiplayer, world and persistence | Versioned modules with Lune tests |

Near-duplicates are detected by structural similarity and folded together, so counts reflect distinct resources, not recolours.
