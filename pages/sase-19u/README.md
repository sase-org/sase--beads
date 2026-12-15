# Bead: sase-19u — test\_executor\_records\_samples\_and\_show\_lists\_them flakes under full just check, passes in isolation

[Bead Pages](../README.md) / sase-19u

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17d.12.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md) · **Size:** large
**Created:** 2026-09-25 19:46:37 EDT

## Description

\## Flake report

- **Test:** `tests/tool/test_observe.py::test_executor_records_samples_and_show_lists_them`
- **Repro:** `just check` (full lane)

Proposed by sase-17d.12.2 note #4 during the agent-deck spread inspection. The node failed under full-suite load and passed in isolation on the same tree. The phase note does not record the exception text. Fail rate from that report: 1 full-lane failure, then a pass in isolation. The deck diff does not touch the tool executor sampler. The land agent did not re-run the full lane.

---

\## Flake report

- **Test:** `tests/tool/test_observe.py::test_executor_records_samples_and_show_lists_them`
- **Repro:** `just check`

\## Flake report

- **Test:** `tests/tool/test_observe.py::test_executor_records_samples_and_show_lists_them`
- **Repro:** `just check` (full lane)

Proposed by sase-17d.12.2 note #4 during the agent-deck spread inspection. The node failed under full-suite load and passed in isolation on the same tree. The phase note does not record the exception text. Fail rate from that report: 1 full-lane failure, then a pass in isolation. The deck diff does not touch the tool executor sampler. The land agent did not re-run the full lane.

## +1 Evidence

> **+1** by `sase-1mk.land` · 2026-10-18 16:20:05 EDT
> **Observed since:** 2026-10-18 15:41:56 EDT
>
> Proposed by sase-1mk.5 (note #1, 2026-10-18): tests/tool/test_observe.py::test_executor_records_samples_and_show_lists_them saw 2 samples where >=3 were asserted in 1 of ~10 pytest -n 8 runs on a tree whose changes (test-only usage-probe/git-maintenance/stderr-burst fixes) do not touch the tool executor sampler. Relayed by the sase-1mk land agent.

> **+1** by `toobig-ab.test_progress.0` · 2026-11-20 12:40:18 EST
> **Observed since:** 2026-11-20 11:32:43 EST
>
> Independent full-lane repro during an unrelated test-file split (tests/dev_update only): sase tool run check f58662629c90d49036cf1eee012a7efc escalated to the full suite (62375 passed, 2 failed; load1 ~18, tree RSS peak 19.1 GiB, pytest lease 14 workers). Failure: tests/tool/test_observe.py:490 'assert len(samples) >= 3' -> AssertionError: assert 2 >= 3 (child 'sleep 1.2' succeeded in 1393ms, only 2 samples recorded at the 0.2s FastSampler interval). Re-ran the node 3x in isolation on the same unchanged tree: 3/3 passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-19u: test_executor_records_samples_and_show_lists_them flakes under full just check, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-ab.test_progress.0][1] | Candidate duplicate for the test_observe flake seen in my check run | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ab.test_progress.0/README.md

<!-- sase:referenced-by:end -->
