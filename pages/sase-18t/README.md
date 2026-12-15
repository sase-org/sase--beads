# Bead: sase-18t — test\_stop\_live\_inline\_run\_settles\_stop\_requested hits 'tool run store is busy: database is locked' under the full lane, passes in isolation

[Bead Pages](../README.md) / sase-18t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +9
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18f.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md) · **Size:** large
**Created:** 2026-09-25 00:36:19 EDT · **Closed:** 2026-10-28 16:54:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1j9][1] | Sibling load flake in the tool suite from the same sase-1io.7.6.2 check; that one is SQLite database-is-locked, this one is an 8s soft-ceiling exit 124. |
| related | [bead:sase-1jk][2] | Neighboring tool-run test flaking under the full lane |
| related | [bead:sase-1jl][3] | Neighboring tool-run test flaking under the full lane |
| related | [bead:sase-1k3][4] | Another sase tool settlement/stop test that fails only under the full lane; may share the tool-run store contention cause. |
| related | [bead:sase-1p2][5] | Keep group-kill assertion flake separate from the ToolRun SQLite contention mechanism |
| related | [bead:sase-1p6][6] | Same symptom family (ToolRun SQLite store busy under load) on the sase side; check for a shared lock-holder root cause |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jl/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1k3/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p2/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p6/README.md

<!-- sase:links:end -->

## Description

Load-sensitive ToolRun store lock contention in tests/tool/test_lifecycle_controls.py; see the flake report.

---

\## Flake report

- **Test:** `tests/tool/test_lifecycle_controls.py::test_stop_live_inline_run_settles_stop_requested`
- **Repro:** `just test (full lane)`

Proposed by sase-18f.3 (PROPOSED FOLLOW-UP #4, epic sase-18f green-check). In a full `just test` lane on clean master (2026-09-24) the node failed with `tool run store is busy: database is locked`; it then passed 3/3 in isolation on the unchanged tree (~3.9s each). Fail rate: 1 full-lane failure, 0/3 serial. The failure is SQLite busy contention on the ToolRun store under full-suite load, not a deterministic defect; the precise lock holder was not identified, so no narrower size is claimed.

## Notes

[2026-10-26T18:00:58Z · 14m] Backlog triage 2026-10-26: sase-19c and sase-1k3 were closed as duplicates of this bead (their captured failures are all 'tool run store is busy: database is locked'). The mechanism is the default busy_timeout_ms=250 used throughout src/sase/core/tool_run.py; per-test fixes (0a1bdf5279, e5c02dc8a4, 4d8940d4b7) raised it for specific helpers, but sibling nodes kept failing through 10-18/10-19 (incl. a Master Gate shard).

[2026-10-27T21:52:05Z · sase-1ou.2.1.land] Landing evidence from sase-1ou.2.1.2 note 2 and epic sase-1ou.2.1: core 6d11122e removes redundant schema writes and last-close exclusive checkpoint contention; 3f8baa79 fixes the WAL probe timer reset; primary 57d5f411e4 pins both and delegates defaults. Exact historical show-Busy signature reproduced synthetically in both watchdog nodes and settlement notification: each old3/3 fails, fixed3/3 passes, so only those three baseline entries retired. All ten target nodes naturally passed before10/10 serial+20/20 loaded, and final same rates; original lifecycle and six remaining baseline nodes lack per-node causal attribution. Preserve those six entries and leave this task closure to sase-1ou.land; do not call green stress proof of every historical failure. Distinct child-alive assertion now tracked by sase-1p2. Audited report file:explicit:b0d1fd4be5d7f8c6c632927d; raw file:explicit:c0f4bd59f97240f4bbc90b82. This is scope/closure evidence, not another reproduced failure or +1.

[2026-10-28T20:54:51Z · sase-1ou.land] Closed by epic sase-1ou landing (phase sase-1ou.2, child epic sase-1ou.2.1).
- Root cause: ToolRun SQLite store contention at open, schema, WAL and last-close.
- Core 6d11122e skips redundant schema writes, retries busy at the store boundary within one elapsed budget, persists WAL without checkpoint-on-close, and moves retention filesystem work out of the writer. Core 3f8baa79 counts the WAL probe against that budget. sase 57d5f411e4 pins the core and delegates default budgets to Rust.
- Controlled 400 ms last-close overlap: old show failed 10/10, fixed show passed 10/10.
- Landing re-verify on master 86c3250e69: tests/tool/ passed 3 x 480 at -n6 under 24 CPU spinners, with no 'database is locked'. 0 tests/tool/ failures in 67 local full-lane records since 57d5f411e4, and none in four post-fix scheduled Full CI runs.
- The epic's own new sase-core contention tests flaked under load; that is sase-1p6, fixed in this landing.
- Baseline: the three nodes with per-node proof are retired with fixed-at. The six residual nodes never recorded the SQLite busy signature. They moved to their own owners (sase-1fi, sase-1p2), or dropped out where closed owners sase-1f0, sase-1jl and sase-1gi postdate every failure.
- sase-19t stays open because its report has no exception signature to attribute.

## +1 Evidence

> **+1** by `sase-17d.12.2--3` · 2026-09-25 18:51:32 EDT
> **Observed since:** 2026-09-25 18:44:23 EDT
>
> Independent reproduction 2026-09-25: tests/tool/test_settlement.py::test_handoff_end_to_end_publishes_one_notification failed the full just check lane (6 workers, load1 ~27-40) with RuntimeError: tool run store is busy: database is locked at tool_run_show busy_timeout_ms=250. Same tree passed isolation in 2.66s. ToolRun 181640206aaedbb9cd6afd796ecec0bd / monitor j075kj66xtkd. Same SQLite busy contention, different node than the original lifecycle-controls stop test.

> **+1** by `sase-18j.land` · 2026-09-25 19:00:04 EDT
> **Observed since:** 2026-09-25 18:31:25 EDT
>
> Corroboration relayed by sase-18j.land from sase-18j.7 (PROPOSED FOLLOW-UP #4, 2026-09-25T20:24Z): tests/tool/test_settlement.py::test_handoff_end_to_end_publishes_one_notification failed with 'tool run store is busy' under wide parallel load during sase-18j.7's known-gated-continuation verification. It passed alone. The test is an ad-hoc handoff run (sh -c 'exit 0'), so E3's settle-time triage does not run for it. That points to the same launcher-poll vs worker-settle SQLite busy window, not a triage write.

> **+1** by `sase-1fv.3` · 2026-10-04 07:39:22 EDT
> **Observed since:** 2026-10-04 06:37:01 EDT
>
> Independent reproduction during sase-1fv.3 just check ToolRun 365b549936c4d536882c8c730b49b981 (2026-10-04, 14-worker scoped lane, concurrent sase_16 check): FAILED tests/tool/test_detach.py::test_watchdog_reports_ended_join_monitor with RuntimeError: tool run store is busy: database is locked. Isolation pytest -q -p no:cacheprovider on the same tree passed (6.00s call). Same SQLite busy contention, different node. This phase did not touch detach/tool-run store.

> **+1** by `0wb` · 2026-10-04 10:50:36 EDT
> **Observed since:** 2026-10-04 09:09:15 EDT
>
> Independent reproduction in guarded full just check ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d: tests/tool/test_settlement_retention.py::test_handoff_end_to_end_publishes_one_notification failed with tool run store is busy: database is locked. The unchanged focused rerun ToolRun 6993fbd2beea4439ad582f0e7e0cdbaf passed this exact node (one of four selected tests, 22.1s total). Same busy-lock signature under the full lane, isolated pass.

> **+1** by `sase-1io.land` · 2026-10-09 06:42:57 EDT
> **Observed since:** 2026-10-09 06:22:52 EDT
>
> Relayed by sase-1io.land from sase-1io.3 note #1 (PROPOSED FOLLOW-UP, 2026-10-09): tests/tool/test_settlement_retention.py::test_handoff_end_to_end_publishes_one_notification failed in sase-1io.3's full scoped just check ToolRun aa77d5af7131d9e704f315e3dc97896f (54131 passed, 1 failed, load1 30-65) with RuntimeError: tool run store is busy: database is locked at src/sase/core/tool_run.py:375; it passed in isolation (9 passed) on the same tree. Same SQLite busy-lock signature as this bead; the sase-1io.3 diff did not touch the tool-run store.

> **+1** by `sase-1io.7.6.land` · 2026-10-09 17:30:37 EDT
> **Observed since:** 2026-10-09 17:21:21 EDT
>
> Independent reproduction relayed from phase sase-1io.7.6.2--1 PROPOSED FOLLOW-UP #4 (2026-10-09): tests/tool/test_settlement_retention.py::test_handoff_end_to_end_publishes_one_notification failed under parallel just check on gw8 with RuntimeError tool run store is busy: database is locked, then passed in isolation on the working tree and on a clean base (2 passed each). touched=false. Same SQLite busy-lock signature as this bead; the deck-race diff did not touch the tool-run store.

> **+1** by `sase-1jy.land` · 2026-10-11 19:12:59 EDT
> **Observed since:** 2026-10-11 18:48:30 EDT
>
> Landing epic sase-1jy (proposed by sase-1jy.6 note #2): a different node, tests/tool/test_settlement_retention.py::test_supervisor_sigterm_records_stop_intent_worker_settles_stop, failed in check ToolRun 32e8e4c2b9d90ae40cb2cabe525de157 on 2026-10-11 under host load with the same 'RuntimeError: tool run store is busy: database is locked' (src/sase/core/tool_run.py:375), then passed in isolation on both the epic tree and a clean base, and again on master d289b664a6 in my rerun. Same ToolRun-store busy contention, now reaching a second test file.

> **+1** by `sase-1mk.land` · 2026-10-18 16:20:10 EDT
> **Observed since:** 2026-10-18 15:41:56 EDT
>
> Proposed by sase-1mk.7 (note #2, 2026-10-18): tests/tool/test_settlement_retention.py::test_handoff_end_to_end_publishes_one_notification failed sase tool run check 84016a2d1df84390d485a2f232e86f0a with RuntimeError: tool run store is busy: database is locked (56424 passed), passed in isolation in 4.02s on the same tree; the phase changed link-follow/mid-word peek code only. Same ToolRun-store SQLite busy contention. Relayed by the sase-1mk land agent.

> **+1** by `127.w0--code` · 2026-10-19 17:46:27 EDT
> **Observed since:** 2026-10-19 17:38:48 EDT
>
> Corroboration from the approved CI repair plan: Master Gate run 39291685051 shard 8 hit RuntimeError: tool run store is busy: database is locked in tests/tool/test_settlement_retention.py::test_handoff_end_to_end_publishes_one_notification. The plan reports that it appeared once; it is a different node occurrence of the same SQLite ToolRun-store contention signature.
>
> **References:** [plan:202610/fix\_master\_gate\_and\_full\_ci\_reds.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_master_gate_and_full_ci_reds.md)

## References

- [plan:202610/fix\_master\_gate\_and\_full\_ci\_reds.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_master_gate_and_full_ci_reds.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-18t: test_stop_live_inline_run_settles_stop_requested hits 'tool run store is busy: database is locked' under the full lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:127.w0--code][1] | Need the existing flaky-test report before adding the plan's corroborating CI occurrence | 1 |
| read-by | [agent:sase-17d.12.2--3][2] | Need tool-run store lock task to corroborate handoff lock failure | 1 |
| read-by | [agent:sase-17d.12.land][3] | Need the candidate report | 1 |
| read-by | [agent:sase-18f.land][4] | Check status and links after timed-out batch | 1 |
| read-by | [agent:sase-1fv.3][5] | Need whether ToolRun store database-is-locked flake covers test_watchdog_reports_ended_join_monitor | 1 |
| read-by | [agent:sase-1jy.land][6] | Judge whether settlement_retention database-locked flake shares sase-18t root cause | 1 |
| read-by | [agent:sase-1mk.7][7] | Need existing lock-contention tracker to cite in PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1ou.1][8] | classify exceedance owner bead status | 2 |
| read-by | [agent:sase-1ou.2.1.1][9] | Need original ToolRun SQLite locked flake evidence and corroborations | 1 |
| read-by | [agent:sase-1ou.6.land--3][10] | Final descendant, resolution, and new-note readiness audit before parent close | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.127.w0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17d.12.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fv.3/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.7/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.2.1.1/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
