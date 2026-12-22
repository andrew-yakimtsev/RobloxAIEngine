# Benchmarks and measured results

Every figure here was recorded from command output during a milestone, on the development workstation (Windows 10, CPU only for retrieval). Conditions and limits are stated for each figure. Failed or unmet targets are included.

## Retrieval and reuse

| Measure | Result | Conditions |
|---|---|---|
| Recall@5, blind set 7 | 98.1 % | V4 M2 final pass, 2026-12-17; one run on a frozen commit; query set written before the change |
| Top-1 accuracy, blind set 7 | **79.5 %, target 85 % not met** | Same run. An earlier blind set (blind 4, V4 M1) reached 86.1 %. Each new blind set is harder and is never tuned against. |
| Top-3 accuracy, blind set 7 | 97.7 % | Same run |
| Functional-duplicate detection | Recall 94.4 %, precision 73.9 % (6 false alarms, 1 miss) | Same run |
| Query latency at 5,000 resources | 7 ms median | V4 M1, local embedding model on CPU |
| Planner model calls on a fixed workload | 72 before the reuse rules, 63 after (measured) | V3 M6 workload benchmark |

Known gap: on gameplay code, the local model cannot always separate cautious "adapt" decisions from queries that have no correct answer.

## Content factories

| Measure | Result | Conditions |
|---|---|---|
| Audio: sounds passing every signal check | 112 of 112 | V4 M3. Checks: structure, decode, format, duration, true peak, clipping, DC, silence, loudness, size, loop seams |
| Audio: rebuild reproducibility | Byte-identical FLAC, Ogg, PNG and JSON | Rebuild test |
| Audio: limiter use | 17 sounds, at most 3.4 dB (limit 4 dB) | V4 M3 build report |
| Audio: human listening review | 0 of 112 reviewed so far | Pending: a person's check |
| VFX families played and cleaned up in Studio | 24 of 24, with 0 leftovers | V4 M4 live Studio run |
| VFX budgets under stress, high profile | Max 289/300 particles, 13/20 emitters, 6/8 lights | V4 M4 live Studio run |
| VFX budgets under stress, mobile profile | Max 118/120 particles, 10/10 emitters, 0 lights | Same |
| Effects, clips and motions passing a Studio playtest | 66 of 71 | 5 creature clips wait for skinned-rig imports |
| 3D assets passing all automated gates | 163 of 163 factory assets | V4 M2; native Studio import of the latest batch is pending a person |

## Gameplay systems (V4 M5)

| Measure | Result | Conditions |
|---|---|---|
| Qualified capabilities | 45 (41 production, 4 foundation) | Library 1.7.0, 108 modules |
| Lune unit tests | 226 in 35 files, passing | 2026-12-18 |
| Single-player Studio scenarios | 36 of 36 expectations | Systems lab, live Studio |
| Two-player Studio scenario | 48 of 48 expectations; **performance check failed** (one 5008 ms server frame, limit 250 ms) | A clean rerun is required; another Studio instance was open, which is suspected but not proven to be the cause |
| Abuse pass | 39 remotes, 3,165 invalid calls, 0 state changes, 0 server errors | Live Studio |

## UI/UX factory (V4 M7)

| Measure | Result | Conditions |
|---|---|---|
| Layout solve time | Median 0.11 ms, 95th percentile 0.32 ms, maximum 0.45 ms | 1,050 solves in the offline Luau runtime. Not Roblox frame cost, which is unmeasured |
| Layout audit time | Median 0.08 ms, 95th percentile 0.20 ms | Same |
| Audit findings, 5 templates | 0 high, 3 medium | 12 simulated device profiles; the 3 medium findings are at 150 % text on a small phone |
| Physical devices tested | 0 | Pending: a person's check |

## Resource assurance (V4 M8)

| Measure | Result | Conditions |
|---|---|---|
| Resources evaluated | 717, no blocking finding | 2026-12-22. A clean result means no known pattern was found, not that a resource is safe |
| Certification levels | 3 production-ready, 473 validated, 9 foundation, 226 experimental, 4 quarantined | Same evaluation |
| Full evaluation, cold and cached | 11.1 s and 5.0 s | Local tool time, measured in V4 M8 on 703 resources |
| One resource and its dependents | 0.48 s | Local tool time |

## Self-expansion (V4 M9)

| Measure | Result | Conditions |
|---|---|---|
| Needs reused, by game | 2 of 5, 6 of 7, 5 of 7 | Three fixture games written to overlap, by the same author as the resources. Shows the mechanism, not a field rate |
| Of the 13 reused | 8 made by another fixture game, 5 from the earlier library | Same |
| Candidates | 10 attempts on 8 candidates: 7 passed, 2 failed, 1 duplicate refused | One failure was planted for the demonstration |
| Validation time per candidate | Median 2.7 s | Local tool time, in a container |
| Search | Of 8 needs another fixture game had met: 2 matched outright, 5 after a confirmation, 1 missed | The missed need shared almost no words with the resource |
| Search as the library grows: right answer first | 83.7 % before, 89.2 % after the final hardening (369 queries on the real library). With 1,050 synthetic look-alikes added: 73.8 % before, 84.7 % after | The query sets were seen during tuning, so this is not a blind result. Proposals where nothing fits rose from 12 to 17 of 99 on the frozen lists |
| Cost saving | Not claimed | The authoring session's usage is not recorded |

## Limits of these numbers

- These are single-machine measurements, and most are one run.
- Persistence is verified with test doubles and Studio memory only. Real DataStores and cross-server behaviour need a published test place.
- Studio evidence for older genre prototypes predates later library changes, and it is not cited here until it is rerun.

## End-to-end builds (V4 M11)

Two small test games, built one after the other by live agents within a fixed limit of 30 calls. A small sample on one PC: it shows the workflow runs, not a success rate.

| Measure | First game | Second game |
|---|---|---|
| Agent calls (succeeded) | 18 (11) | 12 (8) |
| Agent time | 57 min | 38 min |
| Studio checks, first run | 11 of 22 | 18 of 27 |
| Studio checks, after automatic repair | 22 of 22 | 27 of 27 |
| Criteria that wait for a person | 4 of 25 | 6 of 28 |

The builds were not fully unattended. The operator fixed engine defects between runs, restored one agent's lost edits, reset one task record, cleared one wrong pause and drove the Studio runs. Both games have known visual flaws, and their original sounds are not audible yet.

The second game was cheaper, but not only through reuse: defects found during the first build were fixed before the second.
