# Bead: sase-1mr — test\_startup\_update\_toast\_appears\_once\_in\_tui fails in the full sase check lane, passes on focused retries

[Bead Pages](../README.md) / sase-1mr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1m3.7.1.land` · **Size:** large
**Created:** 2026-10-18 18:45:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-19w][1] | Neighbouring update-toast flake (PNG snapshot timeout): different node, same startup toast surface |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19w/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_update_toast_startup.py::test_startup_update_toast_appears_once_in_tui`
- **Repro:** `sase tool run check (sase)`

Proposed by sase-1m3.7.1.5 note #12 (PROPOSED FOLLOW-UP) and filed by the sase-1m3.7.1 land agent.

- FAIL: whole sase `sase tool run check` ToolRun `7bef757b7517b65fc8821fa811fddb88` on 2026-10-18 (exit 1; 56,389 passed, 33 skipped, 21 failed). This node was one of four failures with no existing KNOWN witness.
- PASS: two later focused one-worker retries (`SASE_PYTEST_WORKERS=1`) on the unchanged tree, run against both the current tree and clean primary HEAD with the pre-phase nonblank core 80dc704. No source was edited between the failure and the passing retries.
- Fail rate: 1 failure in 3 observed runs. It has only failed under the full parallel lane; it has not reproduced serially.
- Not caused by the project-stats counter change, which touches only sase-core `project_stats` and the sase core pin, not the TUI or the update toast.
- The node ID matches no existing task. The neighbouring `test_startup_update_toast_png_snapshot` flake (sase-19w) is a different node: a visual-lane timeout on notifications.
- Full logs and JUnit are kept in the phase evidence bundle file:explicit:cf0a3ec863e10c52c0785b78 (`primary-failure-classification.json`); summary in file:explicit:f8fc12f54cb3f9b647451035.

## +1 Evidence

> **+1** by `99--2` · 2026-10-20 10:48:45 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction and focused pass on 2026-10-20: ToolRun 75613688b95536aaaa6fd075fb4c9073 failed tests/ace/tui/test_update_toast_startup.py::test_startup_update_toast_appears_once_in_tui in the parallel full check. The exact node passed in ToolRun e6c36848a858bae47b2e77d142480abf with SASE_PYTEST_WORKERS=1. The deck assertion and contract manifest were the only intervening edits; neither changes startup-toast behavior. Failure appears load-sensitive, matching this flake report.

> **+1** by `sase-1qz.6.1.land` · 2026-11-06 11:27:00 EST
> **Observed since:** 2026-11-06 11:04:31 EST
>
> Landing triage of PROPOSED FOLLOW-UPs from sase-1qz.6.1.1 note #2 and sase-1qz.6.1.3 note #4 (full-check run b076d1283a98a1ab7cccd21b3407e4fb, 2026-11-03): test_startup_update_toast_appears_once_in_tui failed only under the full-suite lane and passed in isolation with the phase changes applied; the hijack-recovery diffs do not touch the update toast. Recorded by the sase-1qz.6.1 land agent.

> **+1** by `sase-1qz.land` · 2026-11-07 05:09:42 EST
> **Observed since:** 2026-11-07 04:20:06 EST
>
> sase-1qz.1 (2026-11-02, ToolRun 4ef1b69fcd) saw the TUI startup update toast test fail in the full check lane and pass on a clean-base rerun, matching this bead's full-lane-only pattern.

## References

- file:explicit:cf0a3ec863e10c52c0785b78

## Lineage

```mermaid
flowchart TD
    n0["sase-1mr: test_startup_update_toast_appears_once_in_tui fails in the full sase check lane, passes on focused retries [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:99--5][1] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:sase-1qz.6.1.3--1][2] | Need task status to cite it in strict_successor check-failure triage note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qz.6.1.3.md

<!-- sase:referenced-by:end -->
