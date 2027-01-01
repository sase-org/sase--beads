# Bead: sase-29f.1.6 — Prove the speed and the safety rules at real archive size

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.6` · **Size:** medium
**Created:** 2026-12-30 20:23:35 EST · **Closed:** 2026-12-31 17:38:51 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

prove: test concurrent relaunches in separate processes, add a relaunch benchmark, measure on a private copy of athena's stores, fix what misses the targets, and update the docs.

## Notes

[2026-12-31T16:43:50Z · sase-29f.1.6] PROPOSED FOLLOW-UP: make the name source scan cheaper in sase-core — a scan and its stat-only signature walk about 122,700 files one after the other. That is 0.7 s per signature and 2.3 s per scan while the files are in memory, but 7 to 12 s once other work has pushed them out, which is what still puts a single relaunch over 30 s on a loaded athena. Stat and check cached rows on a few threads, as the parsing already does. Needs a core change and a pin move.

[2026-12-31T16:44:00Z · sase-29f.1.6] PROPOSED FOLLOW-UP: a cleanup on a machine without a verified projection still checks every bundle before it ends — measured once at 132 s alone and 74 to 93 s for four at once, with nothing in memory. It happens once per machine after the upgrade, unless the startup sync of the TUI gets there first. The cleanup could write its own change and leave the full check to the background worker. Four cleanups at once also each do their own full check.

[2026-12-31T16:44:07Z · sase-29f.1.6] PROPOSED FOLLOW-UP: a single launch validates its names twice — launch_single_agent and then execute_launch_plan both call validate_launch_name_requests for the same prompts, each holding the name lock for about 1.5 s. With four launches at once that is about 12 s of lock time.

[2026-12-31T22:38:01Z · sase-29f.1.6] PROPOSED FOLLOW-UP: flaky test — tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut] failed once in sase tool run check 7331146fba28242e41b9634bd51f92d3 with "could not lock config file .git/config: File exists" on git config gc.pruneExpire, then passed 3 of 3 unchanged reruns.

[2026-12-31T22:38:09Z · sase-29f.1.6] RESULTS on private copies of athena (31k artifact folders, 86.5k bundles, 40k names), before (d2d9e9580d) -> now, wall time of each proc, slowest of four for four at once. Running agent alone: cleanup 62 -> 3.1-3.8 s, sase run 159 -> 22-31 s. Finished alone: 14 -> 4.8-14 s, 162 -> 23-34 s. Session alone: 4.6-5.5 s, 25-29 s. Four running: 69 -> 4.0-4.4 s, 245 -> 39-44 s. Four finished: one old cleanup failed with a locked index; now 5.0-6.7 s and 34-36 s. Four sessions: 5.0-8.9 s, 36-71 s. GOAL: met in 13 of 16 warm batches. Missed by 1 and 4 s (launch) and once by 4 s (cleanup) right after the copy, and by 11 s for four sessions while the host stalled on disk and memory. First use after the upgrade: launch 27 s alone, 36 s for four, but the cleanup before it took 132 s for the one-time full check. Counts per launch: one rebuild, two scans (three for a session), no locked fallback, at most 4 files parsed, no full projection sync. Lock wait up to 17 s for four. Unmeasured: runner start, its own name claim, workspace preparation, runner slot wait. Details in docs/contribute/perf-runbook.md.

[2026-12-31T22:38:16Z · sase-29f.1.6] FOR LAND: the phases before this one measured 46 s alone and 115 s for four at once at dcfe340eaf, so this phase also changed the name code. A wipe looks up its names in the scan that its catalog uses, a rebuild that loses a race keeps its scan and leaves removed agents out, validation and the session check ask only about their own names, and sase run pauses the garbage collector. It also fixed a hole in reserved_spellings_of: an agent that started after the last scan was reported as free once a later reservation had rewritten the registry (rule 4). Bryan has to restart the TUI to run the new code.

[2026-12-31T22:38:30Z · sase-29f.1.6] VERIFIED: sase tool run check 7331146fba28242e41b9634bd51f92d3 on top of a0d270c2b5 passed every lint gate and 75428 tests. Two failed: a reviewed-site audit that this phase had to extend (fixed after the run, passes now) and the git config flake noted above. The full check was not rerun after that one test-file edit. New tests: four relaunches in separate processes while a fifth starts agents, with and without the forced locked fallback; two racing claims for one name; every name has the owner that a rebuild gives it; leaving out any removed agent equals a new scan. Breaking the name lock or the freed-owner guard on purpose makes them fail. Benchmark: just bench-agent-relaunch. The private copies are deleted.

[2026-12-31T22:38:51Z · sase-29f.1.6] Relaunch race tests, benchmark, real-size measurements, fixes and docs are done; see the RESULTS and VERIFIED notes. Goals met in 13 of 16 warm batches, the misses came with a busy host.

## Dependencies

- **Depends on:** [sase-29f.1.4](sase-29f.1.4.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [sase-29f.1.5](sase-29f.1.5.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md) | [sase-29f.1.6](sase-29f.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8897c55`](https://github.com/sase-org/sase/commit/8897c5522ba1e8cc32a3cbdb27504d1803671136) | perf(agent-names): relaunch from one scan and prove it at real archive size | [sase-29f.1.6](sase-29f.1.6.md) | 2026-12-31 17:40:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.5][1] | Need sibling phase status and notes | 1 |
| read-by | [agent:sase-29f.1.6][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
