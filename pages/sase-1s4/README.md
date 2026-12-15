# Bead: sase-1s4 — Find the test that leaves a stale lock in the real checkout

[Bead Pages](../README.md) / sase-1s4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.land.md) · **Size:** large
**Created:** 2026-11-07 23:38:51 EST

## Description

Proposed by sase-1rq.2.1.4.1.3 note #8. Monitor aa3fzgn042n3 on 4a7ce0f330 left a zero-byte .git/index.lock at 2026-11-07 19:50:03 EST (+2821.7s), no holder afterwards; it had to be removed before host finalization. Likely an index-refreshing git command killed mid-write, but root cause is not proven. In-flight candidates: tests/llm_provider/test_commit_finalizer_auto_sdd_status.py, tests/test_commit_type_tag_contract.py, tests/test_commit_workflow_bead_lifecycle_e2e.py, tests/doctor/test_checks_project.py, tests/test_bead/test_task_beads.py, tests/test_linked_repo_materialization.py. Extend tests/_checkout_leak_guard.py to identify newly created .git/*.lock per test without touching pre-existing/foreign locks, reproduce with restricted candidates and their shard order, then isolate test Git work in temp repos. Do not add blanket lock deletion. Large size because causal test and mechanism require investigation. All-status searches, last-week sweep, and active epic review found no matching lock-creation issue; this is not the bounded production lock-probe timeout.

---

\## Bug

- **Location:** `tests/_checkout_leak_guard.py; real checkout .git/index.lock`

Relayed observed incident: aa3fzgn042n3 full 26-worker/two-CPU repeat on 4a7ce0f330, lock first seen +2821.7s. Use recorded in-flight candidates and per-test Git-lock guard to attribute the writer; not yet deterministic.

Leaves the workspace unable to write the Git index or complete host commits until safely recovered.

## +1 Evidence

> **+1** by `sase-1tz.2.1.land` · 2026-11-20 07:07:00 EST
> **Observed since:** 2026-11-20 06:41:17 EST
>
> Relayed by the sase-1tz.2.1 land agent from sase-1tz.2.1.11 note #4: on 2026-11-19 a zero-byte .git/index.lock appeared in the real sase_16 workspace checkout twice with no git process alive - (1) about 13:46 EST in the middle of 'sase tool run check' after it escalated to the full test lane, and (2) at 14:29:58 EST during 'pytest -m slow tests/ace/tui/bench_tui_jk.py'. Both times 'git stash' failed with 'could not write index' until the lock was removed by hand after confirming no holder. The second occurrence narrows the candidate set: a slow-marked TUI j/k bench run (not the full lane) was in flight, so the writer is either in bench_tui_jk's fixtures/app startup or a background git process those benches spawn against the real checkout. Unrelated to the epic's own diff.

## Lineage

```mermaid
flowchart TD
    n0["sase-1s4: Find the test that leaves a stale lock in the real checkout [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Separate fresh lifecycle defects from tasks already owned by active epics and investigate host safety candidates | 1 |
| read-by | [agent:research.4a.cld][2] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.gem][3] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][4] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 3 |
| read-by | [agent:research.6j.grk][5] | Need lifecycle, install, and recovery bug evidence for ranking | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][6] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][6] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][6] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][6] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][6] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][6] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][6] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][6] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][6] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][6] | Check whether related contention beads recurred in this inventory | 1 |
| read-by | [agent:sase-1tz.2.1.land][7] | Item 5: corroborate stale index.lock task with sase-1tz.2.1.11 note #4 evidence | 2 |
| read-by | [agent:sase-1vy.land][8] | Land agent verifying the epic fixed these picked task beads before closing them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
