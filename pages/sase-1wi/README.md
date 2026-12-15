# Bead: sase-1wi — Bound the ToolRun store WAL and stop refused monitor starts from failing sessions

[Bead Pages](../README.md) / sase-1wi

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.land`
**Created:** 2026-12-04 07:11:37 EST · **Closed:** 2026-12-04 09:04:53 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tool_run_store_wal_bound.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md

<!-- sase:links:end -->

## Description

The ToolRun store's WAL stays bounded, so cold opens no longer run a long WAL recovery that exceeds store busy budgets. `sase monitor start` joins survive brief store contention. A monitor refused during its starter's turn no longer reports the whole session as failed.

## Notes

[2026-12-04T13:12:02Z · sase-1wi.land] LAND AUDIT: All three closed phases and all five child notes reviewed. Source/commit audit: sase-core 9311bc4b, sase 74494cc12c and a897cb00f0. All 62 focused monitor-budget/session-model tests pass. Integration: only non-epic commit after creation is 0959db9015 (sudo path resolution/title constant); inspected it and found no overlap. Both remotes match the audited tips. No epic-symbol exemptions. FOLLOW-UP TRIAGE: phase .2 note #1 warmup GC plus phase .3 note #1 map to existing sase-1v2; phase .2 countdown GC maps to sase-1vx. Added attributed notes on both; declined duplicate tasks and +1s because no independent lander reproduction and .3 triage already names the owner. No credible causal link from this epic or another active epic was found for these pre-existing exact-node flakes. BLOCKER: reproduced a plan-root fallback with plan_chain_root=True, no concrete main step, DONE at T3, refused failed monitor at T2<T3: apply_status_overrides changes root to TESTED/Failed. _agent_status_apply excludes plan roots from headline_rows, so the selector cannot match the starter. Remaining epic work will be a single small tale whose final step closes this epic. No parent_bead is linked.

[2026-12-04T13:17:02Z · sase-1wi.land] FOLLOW-UP TRIAGE COMPLETE: the only phase proposals were .2 note #1 (two GC nodes) and .3 note #1 (same warmup node). Outcomes: existing sase-1v2 and sase-1vx received attributed evidence notes; no duplicates or unsupported +1s. Additional plan-permitted deferral found during the .3 audit: CLI agent show still selects the latest-started failed monitor through Rust select_named_agent; its hit/observation wire lacks stop times and monitor role. Direct binding reproduction selects alpha--mon/failed over completed alpha--code. Filed distinct large bug task sase-1wj, READY, related to .3, after all-status searches, recent-task sweep, active-epic review, and verifying the selector owner sase-1t3.6.1 is closed. This predates sase-1wi and is explicitly outside .3 when a wire extension is required. The reproduced TUI fallback-plan-root defect stays epic work in the repair tale. Global editable-core rebuild proposal is still owed: sase gate list --all --agent sase-1wi.1 returned no gates; the tale closeout must propose it via /sase_gate and must not execute a global rebuild itself. No global install was performed in this audit.

[2026-12-04T14:04:53Z · sase-1wi.land] CLOSEOUT: The three approved implementation commits are in place: sase-core 9311bc4b (post-commit WAL TRUNCATE above 16 MiB with a bounded allowance and journal_size_limit), sase 74494cc12c (2 s monitor ToolRun busy budgets), and sase a897cb00f0 (exclude a synchronously refused monitor from the session headline while retaining its Failed row). Repaired the remaining TUI fallback-plan-root case: when no concrete main planner step is loaded, the plan root is available to the shared headline selector as the compatibility starter in active and terminal selection; when main is loaded, the aggregate root is not added as a duplicate starter. Done and Running fallback roots retain their own lane under refused monitors, the monitor remains Failed and in the session roster, repeated normalization is stable, and a later real continuation supersedes the monitor.

Verification: 110 focused session/monitor model tests passed. Targeted failed-session visual capture passed at both 120x40 and 80x40; both screenshots matched their goldens, with no skipped or unstable nodes. `sase tool run check` completed exit 1 with verdict no_new_failures: every lint stage passed and the only test failure was the known warmup-GC case already tracked by sase-1v2. ToolRun diagnostics also recorded a transient SQLite busy timeout while enabling WAL during result recording; the run settled with complete evidence. The epic-symbol query is empty.

Integration audit after the previously audited tips found no newer sase or sase-core commits to reconcile: sase remains at a897cb00f0 and sase-core at 9311bc4b. The previously reviewed non-epic sudo commits do not overlap this repair.

Follow-up dispositions preserved: phase .2 note 1 warmup and countdown GC flakes and phase .3 note 1 warmup flake map to existing sase-1v2 and sase-1vx, which have attributed evidence notes. Duplicate tasks and +1s were declined because this lander did not independently reproduce them and phase .3 already recorded sase-1v2 as KNOWN. The separate CLI `agent show` parity issue remains ready task sase-1wj related to phase .3; its Rust named-selection wire lacks monitor-role and stop-time information, so it is deferred and not implemented here.

Runtime activation remains separately gated and pending human approval. No global editable-core rebuild or live WAL acceptance has occurred in this turn. The approved gate will explain the expected first successful maintenance write, one-time backfill, and post-approval WAL-size/cold-open-latency verification.

[2026-12-04T14:44:01Z · sase-1wi.land] CLOSED-BEAD LAUNCH: agent sase-1wi.land launched against this closed bead; status left closed.
Launch submitted 2026-12-04T14:42:35.012270Z; run 20261204094236.
Prior close: 2026-12-04T14:04:53Z · done.

[2026-12-04T14:48:25Z · sase-1wi.land] RELAUNCH VERIFICATION (closed-bead relaunch; bead left closed, no work redone): sase HEAD = origin/master = dc4887d32f and sase-core origin/master = 9311bc4b, so no post-close drift to integrate. Repair commit dc4887d32f matches the closeout note; 58 focused tests (monitor busy budget + a897cb00f0/dc4887d32f session-model tests) pass; epic-symbols empty; just symvision clean; plan files tool_run_store_wal_bound.md and refused_monitor_plan_root_landing.md both status: done. Runtime activation correction to note #3: no rebuild gate was ever staged (gate list for sase-1wi.land is empty), but none is owed. The global editable sase_core_rs.abi3.so was rebuilt 2026-12-04 08:13:23 EST, after 9311bc4b (07:54 EST), and the live store confirms the fix: ~/.sase/tools/runs.sqlite-wal is 8.4 MB (was 826 MB) and a cold read-only open plus query takes 4.6 ms (was 284 ms), meeting the plan's whole-epic WAL-size and cold-open criteria. Follow-ups unchanged: sase-1v2, sase-1vx (GC flakes) and sase-1wj (CLI agent show parity) remain READY. No parent_bead.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wi.1](sase-1wi.1.md) | Keep the ToolRun store WAL bounded (sase-core) | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [sase-1wi.2](sase-1wi.2.md) | Give monitor-start ToolRun join operations a real busy budget (sase) | ✓ closed | small | 2026-12-04 | 1 | 1 |
| [sase-1wi.3](sase-1wi.3.md) | A monitor refused during its starter's turn does not fail the session (sase) | ✓ closed | medium | 2026-12-04 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wi: Bound the ToolRun store WAL and stop refused monitor starts from failing sessions [closed]"]
    n1["sase-1wi.1: Keep the ToolRun store WAL bounded (sase-core) [closed]"]
    n2["sase-1wi.2: Give monitor-start ToolRun join operations a real busy budget (sase) [closed]"]
    n3["sase-1wi.3: A monitor refused during its starter's turn does not fail the session (sase) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md) | [sase-1wi.1](sase-1wi.1.md) | 1 |
| [bbugyi200.athena.sase-1wi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.2/README.md) | [sase-1wi.2](sase-1wi.2.md) | 1 |
| [bbugyi200.athena.sase-1wi.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.3/README.md) | [sase-1wi.3](sase-1wi.3.md) | 1 |
| [bbugyi200.athena.sase-1wi.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wi.land.md) | [sase-1wi](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9311bc4`](https://github.com/sase-org/sase-core/commit/9311bc4b1bff8dad8cc013484d2d988ae19ea163) | feat(tool-run): keep the ToolRun store WAL bounded | [sase-1wi.1](sase-1wi.1.md) | 2026-12-04 07:54:11 EST |
| sase | [`74494cc`](https://github.com/sase-org/sase/commit/74494cc12cc2c4f369c992b5787d77e5f0b762c4) | feat(monitor): give monitor-start ToolRun joins a real busy budget | [sase-1wi.2](sase-1wi.2.md) | 2026-12-04 08:02:19 EST |
| sase | [`a897cb0`](https://github.com/sase-org/sase/commit/a897cb00f06a781cd375b29247a52c54af8ca100) | fix(tui): keep refused monitors from failing session lanes | [sase-1wi.3](sase-1wi.3.md) | 2026-12-04 08:05:27 EST |
| sase | [`dc4887d`](https://github.com/sase-org/sase/commit/dc4887d32fbc40e18008b712354daf457bde077b) | fix(tui): preserve fallback plan-root status on refused monitor | [sase-1wi](README.md) | 2026-12-04 09:09:22 EST |
| sase--plans | [`sase--plans@f98ad82`](https://github.com/sase-org/sase--plans/commit/f98ad82f825efba2822314c131a7a6f6d4099a0a) | chore(plan): mark ToolRun WAL epic complete | [sase-1wi](README.md) | 2026-12-04 09:10:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wi.1][1] | Need epic scope and decisions | 1 |
| read-by | [agent:sase-1wi.3][2] | Need the epic decisions and phase notes before implementing this assigned phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.3/README.md

<!-- sase:referenced-by:end -->
