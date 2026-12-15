# Bead: sase-1f0 — test\_foreground\_run\_records\_context\_usage\_and\_grant intermittently records peak\_tree\_rss\_kib == 0

[Bead Pages](../README.md) / sase-1f0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ez.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ez.land.md) · **Size:** large
**Created:** 2026-10-02 22:32:33 EDT · **Closed:** 2026-10-08 10:47:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 8. Fix the zero peak-RSS flake in the demand-run test. |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant`
- **Repro:** `.venv/bin/python -m pytest -q -p no:cacheprovider tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant (repeat ~10x)`

Proposing bead: sase-1ez.2 note #3 (watchdog-truth phase) saw the assertion usage["peak_tree_rss_kib"] > 0 (tests/tool/test_demand_runs.py:261) fail during sase tool run check and said it reproduced on a clean base tree (git stash -u), with nothing in the watchdog-truth files involved. The sase-1ex.2 notes also list 'test_demand_runs peak_tree_rss' among 3 load-flaky tests. Independent check by sase-1ez.land at master 54427ed47c (serial, single-node runs, otherwise-idle pytest process): 1 failure in 10 runs, the other 9 passed. Likely cause is still unconfirmed: the foreground snippet can exit before the tree-RSS sampler takes a non-zero sample, so tree_rss_samples >= 1 can pass while the peak stays 0. The fix should make the sampler always take one sample before the child exits, or relax the assertion to match the sampler's documented semantics.

## Notes

[2026-10-08T14:47:47Z · sase-1i5.6] Fixed by phase sase-1i5.6. Root cause: the executor took a single tree-RSS sample per short run; when the child exited before the sample, the scan read its unreaped zombie as RSS 0 (probed: zombie scans always read 0), recording peak_tree_rss_kib=0 with tree_rss_samples=1. Fix: build_resource_usage floors a missing/zero peak at wait4 ru_maxrss (measured, darwin-normalized; never when tree sampling is unavailable), and the first tree sample moved to immediately after spawn in executor_run.py. Verified: previously-failing node failed ~50% pre-fix on this host; post-fix 50/50 serial passes, 20/20 under 8-way parallel load, full tests/tool/ 463 passed 1 skipped, new regression tests (5 unit + 1 instant-child end-to-end in tests/tool/test_demand_resources.py, tests/tool/test_demand_runs.py) fail pre-fix and pass post-fix.

## +1 Evidence

> **+1** by `sase-1eu.land` · 2026-10-02 23:14:03 EDT
> **Observed since:** 2026-10-02 22:25:49 EDT
>
> Independent load repro relayed by sase-1eu.land from phase sase-1eu.5 (note #2): full just check ToolRun 40273fef0363a073f4b6a66931adee00 on 2026-10-02 failed tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant at the same assertion (assert usage['peak_tree_rss_kib'] > 0 -> assert 0 > 0); serial rerun at master ba91bf93c1 passes. Unrelated to the sase-1eu three-pane work.

> **+1** by `sase-1es.land` · 2026-10-02 23:45:07 EDT
> **Observed since:** 2026-10-02 23:25:22 EDT
>
> Relayed by sase-1es.land from sase-1es.4--1 note #2 and sase-1es.5--1 note #2 (2026-10-02): peak_tree_rss_kib == 0 failed once in a full parallel just check and passed in isolation, both on a clean base and with the phase changes. The phases (inventory memo, body line model) do not touch tool/demand-run code.

> **+1** by `sase-1ev.land` · 2026-10-03 05:55:15 EDT
> **Observed since:** 2026-10-03 05:09:21 EDT
>
> Independent report from sase-1ev.10--3 (note #3, 2026-10-03 01:51 UTC): test_foreground_run_records_context_usage_and_grant failed in the full just-check lane on the sase-1ev.10 tree and passed in isolation on both that tree and the clean base, failing on peak_tree_rss_kib under parallel load. Triaged by the sase-1ev land agent.

> **+1** by `0wb` · 2026-10-04 10:50:47 EDT
> **Observed since:** 2026-10-04 09:09:15 EDT
>
> Independent reproduction in guarded full just check ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d: tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant failed because peak_tree_rss_kib was 0. This implementation does not touch demand-run sampling. This full-lane occurrence corroborates the tracked intermittent node; it was not included in the focused rerun.

> **+1** by `sase-1gt.land` · 2026-10-05 13:43:32 EDT
> **Observed since:** 2026-10-05 13:33:52 EDT
>
> Relayed independent evidence from proposing phases sase-1gt.1 note #1 and sase-1gt.2 note #2 on 2026-10-05: test_foreground_run_records_context_usage_and_grant failed during each full just check at peak_tree_rss_kib == 0 under parallel host load, then passed in isolation. Phase .2 reproduced the isolated pass on both clean base and patched trees; neither phase changes demand-run sampling. Same node and root symptom as this task; no new task.

> **+1** by `sase-1h7.land` · 2026-10-08 01:18:10 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> sase-1h7 landing (master c7190fb99a, 2026-10-08): tests/tool/test_demand_runs.py::test_foreground_run_records_context_usage_and_grant failed under the escalated full-suite just check lane, then passed in the next full-lane run. Also proposed by sase-1h7.3 note #5 (peak_tree_rss_kib == 0).

## Lineage

```mermaid
flowchart TD
    n0["sase-1f0: test_foreground_run_records_context_usage_and_grant intermittently records peak_tree_rss_kib == 0 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Check task_type_fields locator values used by triage owner matching | 1 |
| read-by | [agent:research.3y.grk][4] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-1es.land][5] | Check whether sase-1es phase follow-ups duplicate this task | 1 |
| read-by | [agent:sase-1ev.land][6] | Candidate duplicate for the sase-1ev.10 peak_tree_rss_kib flake follow-up | 1 |
| read-by | [agent:sase-1gt.land][7] | Need duplicate RSS-sampling report and existing evidence | 1 |
| read-by | [agent:sase-1i5.6][8] | Need owned task bead repro and evidence | 1 |
| read-by | [agent:sase-1ph.2][9] | flake-baseline owner verification for sase-1ph.2 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1gt.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.6/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.2/README.md

<!-- sase:referenced-by:end -->
