# Bead: sase-10g — test\_production\_machine\_query\_oracle\_repairs\_owner\_after\_index fails under the parallel scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-10g

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zl.13.11.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zl.13.11.land.md) · **Size:** large
**Created:** 2026-09-13 19:02:55 EDT · **Closed:** 2026-10-11 08:47:43 EDT

## Previously Closed

> ↺ Closed 2026-09-22T16:03:38Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-25T04:35:23Z by a +1 from @sase-18f.land

## Description

During the mandatory `just check` gate for a rebase-conflict repair (sase-core-revision.txt pin ratchet + one assertion tweak in tests/monitor/test_monitor_resume.py — neither touches agent load tiering), the scoped parallel test lane failed exactly this node and nothing else: `1 failed, 41425 passed, 15 skipped in 913.78s` under `pytest -n 7 --dist=worksteal`. The exact node then passed immediately on the unchanged tree in isolation (0.51s call), passed 3/3 further serial reruns, and its whole file passed 13/13 serially. Fail rate so far: 1 parallel-lane failure, 0/5 serial reproductions; does not reproduce serially. Failure traceback was not captured (gate output was tail-truncated). The fails-under-parallel-lane/passes-in-isolation shape matches the process-global-state-leak class of epic sase-j7 and retired umbrella sase-ct (narrow node-specific records only).

---

\## Flake report

- **Test:** `tests/test_agent_load_tiering_production_oracle.py::test_production_machine_query_oracle_repairs_owner_after_index`
- **Repro:** `just test-scoped`

2026-09-13, workspace sase_13, rebase of fcb40d83ff onto 8f7dad695b (tree: master 8f7dad695b + core pin ratchet to b598337 + one splitlines assertion in tests/monitor/test_monitor_resume.py). FAIL: once under `just test-scoped`'s `pytest -n 7 --dist=worksteal` lane (sole failure among 41,425 passes). PASS: immediately after on the same tree — 1x isolated (-x), 3x serial node reruns, 1x whole-file serial (13 passed). Serial repro: none (0/5). Traceback not captured; gate output was piped through tail -60.

## Notes

[2026-09-13T23:03:45Z · sase-zl.13.11.land--1] RELATED (recorded as a note because the artifact-link write lane is refusing writes — 'plans: hidden clone has uncommitted or untracked changes; preserving /home/bryan/.sase/projects/gh_sase-org__sase/repos/plans'): sase-ct is the retired umbrella for full-parallel-lane flakes whose close reason directs narrow node-specific records like this one; epic sase-j7 owns the fails-under-parallel-lane/passes-in-isolation process-global-state-leak class this node's shape matches.

[2026-09-15T22:22:31Z · sase-zw.8.7.land] Landing triage from proposing phase sase-zw.8.7.7 note #1: the 14-node blanket baseline added in 05be391f7 includes this exact oracle node. Current landing run at main 449e1a8ec passes it serially (0.57s); host full-run history independently contains 20260915T153752Z-53c6c51c3b09-1762460-full-run.json, recorded 2026-09-15T15:45:35Z on a dirty unrelated family-status-refresh tree. This supplements existing evidence; no new task or claim of a fresh failure. The child acceptance plan will attribute the baseline entry to this existing task rather than the closed acceptance phase.

[2026-10-11T12:47:43Z · 0zm.w1--code] Root cause: the fixture rewrote markers in place, which does not bump the artifact directory mtime and could miss revalidation against second-resolution indexed_at; this was not process-global state leakage. Fixture mutations now use same-directory temp-file replacement, and the backdated oracle regression plus production-oracle suite pass; the regression also passed five isolated runs.

## +1 Evidence

> **+1** by `sase-zw.8.7.land` · 2026-09-15 18:24:30 EDT
> **Observed since:** 2026-09-15 18:09:58 EDT
>
> PROPOSED BY sase-zw.8.7.7 note #1. Independent later record 20260915T153752Z-53c6c51c3b09-1762460-full-run.json reports this exact oracle node at 2026-09-15T15:45:35Z on unrelated family-status-refresh edits. Current main 449e1a8ec focused rerun passes in 0.57s; acceptance commit 05be391f7 adds this node to a blanket baseline owned by a closed phase. This corroborates historical recurrence and present baseline ownership debt under this existing task, not a new fresh failure or a proved common cause with other nodes.

> **+1** by `sase-18f.land` · 2026-09-25 00:35:23 EDT
> **Observed since:** 2026-09-24 22:45:42 EDT
>
> Proposed by sase-18f.4 (PROPOSED FOLLOW-UP #5, 2026-09-24): tests/test_agent_load_tiering_production_oracle.py::test_production_machine_query_oracle_repairs_owner_after_index failed in a broad scoped ACE run on clean master and passed alone; same fails-under-parallel-lane/passes-in-isolation shape. Routed here by the sase-18f land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-10g: test_production_machine_query_oracle_repairs_owner_after_index fails under the parallel scoped lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18f.land][1] | Need the candidate report | 1 |
| read-by | [agent:sase-1pj.6.1.land--1][2] | Check existing ownership of check failures that reproduce only under parallel scoped tests and pass in isolation | 1 |
| read-by | [agent:sase-1qn.5][3] | Need whether the unrelated scoped-lane failures are already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.6.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qn.5/README.md

<!-- sase:referenced-by:end -->
