# Bead: sase-19r — test\_auto\_refresh\_task\_keeps\_loop\_live\_and\_coalesces\_ticks flakes in the full check lane

[Bead Pages](../README.md) / sase-19r

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0se--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0se.md) · **Size:** large
**Created:** 2026-09-25 17:43:14 EDT · **Closed:** 2026-10-27 09:02:52 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_event_handlers_auto_refresh_clean_ticks.py::test_auto_refresh_task_keeps_loop_live_and_coalesces_ticks`
- **Repro:** `sase tool run check` (the check run escalated to the full parallel pytest lane); rerun the exact node on the unchanged tree to distinguish a deterministic regression.

During unrelated Claude OAuth refresh-lock retry verification on 2026-09-25, `just check` escalated to the 14-worker full pytest lane and failed this exact node. The unchanged-tree focused rerun passed, establishing an intermittent full-lane/pass-on-rerun failure. The assigned implementation changes Claude OAuth refresh locking and does not touch ACE auto-refresh event handling. Fail rate observed: 1 failure in 1 full-lane observation, followed by 1 passing exact-node rerun; serial behavior beyond that rerun is unconfirmed.

---

\## Flake report

- **Test:** `tests/ace/tui/test_event_handlers_auto_refresh_clean_ticks.py::test_auto_refresh_task_keeps_loop_live_and_coalesces_ticks`
- **Repro:** `sase tool run check; .venv/bin/python -m pytest tests/ace/tui/test_event_handlers_auto_refresh_clean_ticks.py::test_auto_refresh_task_keeps_loop_live_and_coalesces_ticks -vv`

Full 14-worker check lane failed once; exact unchanged-tree rerun passed once. The unrelated OAuth refresh-lock implementation does not touch ACE auto-refresh handlers. Serial behavior is not yet established.

## Notes

[2026-10-27T13:02:52Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_auto_refresh_task_keeps_loop_live_and_coalesces_ticks has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-19r: test_auto_refresh_task_keeps_loop_live_and_coalesces_ticks flakes in the full check lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0se--5][1] | Need to confirm the observed auto-refresh test flake was recorded with evidence before finalizing the separate Claude OAuth retry implementation. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0se.md

<!-- sase:referenced-by:end -->
