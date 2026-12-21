# Engineering decisions

Selected decisions, the problem behind each, and the trade-off accepted.

## 1. Deterministic control, AI for content

**Problem.** Letting a model decide scheduling, retries and acceptance makes runs unpredictable and expensive, and their failures hard to explain.

**Decision.** The orchestrator, gates and evidence rules are plain Python with no AI in the control path. AI does creative and implementation work inside one bounded task at a time.

**Trade-off.** More code to maintain, in exchange for reproducible runs and costs that stay inside a fixed subscription budget.

## 2. Evidence bound to source hashes

**Problem.** A test that passed yesterday says nothing about code that changed since. Early on, games were judged complete from code generation and unit tests, and defects that only show in play went unnoticed.

**Decision.** Each QC result records the hash of the source it ran on. Studio results are accepted only with a matching nonce and hash, and "pending" never counts as a pass.

**Trade-off.** A shared library change makes many games' Studio evidence stale at once. That cost is visible, and the freshness check schedules reruns instead of hiding it.

## 3. Pinned library versions with per-game locks

**Problem.** Games mapped whole library folders, so any library edit changed every game's build and invalidated its evidence.

**Decision.** Modules carry release hashes and versions, and games carry lock files. A released change shows as drift until a game is explicitly upgraded. An unbumped source change fails the library check.

**Trade-off.** Upgrades are an explicit step, but shipped games stop changing underneath their evidence.

## 4. Procedural generators instead of paid generation

**Problem.** Paid AI generation of meshes, audio or textures conflicts with a no-extra-spending constraint, and its licensing and reproducibility are unclear.

**Decision.** Parameterised generators for 3D assets (headless Blender), audio (numpy synthesis), effects and animations. Every recipe is seeded. Audio rebuilds byte-identical files, and 3D assets rebuild the same geometry fingerprint.

**Trade-off.** Visual and sonic range is limited by the generators. Quality is reviewed by a person before production use.

## 5. Human gates that cannot be bypassed from code

**Problem.** An automated pipeline that can record its own approvals is only as trustworthy as its least careful step.

**Decision.** Listening and visual verdicts, uploads, publishing and milestone approvals belong to a person. Verdicts are bound to content hashes and recorded only at an interactive terminal. Forged evidence is rejected, and that rejection has its own tests.

**Trade-off.** Milestones can be only "conditionally approved" while their human items stay open. The documentation says so rather than rounding up.

## 6. Hybrid retrieval with a local model

**Problem.** Lexical search missed synonyms, so resources that already existed were regenerated.

**Decision.** Lexical ranking plus a small local embedding model, both behind the same trust gates, measured on blind query sets frozen before each change.

**Trade-off.** CPU-only inference limits the model size. Top-1 accuracy (79.5 % on the latest blind set) is below the 85 % target, and the remaining errors are documented.

## 7. Reporting failures as failures

**Problem.** A multi-client Studio run passed all 48 gameplay expectations but recorded one 5008 ms server frame against a 250 ms limit. Another Studio instance was suspected as the cause.

**Decision.** The run stays recorded as failed until a clean rerun. A suspected environmental cause is not treated as proof.

**Trade-off.** The milestone report looks worse, and it is accurate.
