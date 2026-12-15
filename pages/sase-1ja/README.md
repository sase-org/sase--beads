# Bead: sase-1ja — test\_mutation\_completion\_after\_unmount\_invalidates\_memo sees an extra catalog load under Master Gate

[Bead Pages](../README.md) / sase-1ja

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1io.7.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1io.7.6.land.md) · **Size:** large
**Created:** 2026-10-09 17:36:21 EDT · **Closed:** 2026-10-26 13:59:37 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_cached_open.py::test_mutation_completion_after_unmount_invalidates_memo`
- **Repro:** Master Gate sharded `just test` (shard 7/8, 3 xdist workers)

Master Gate run 37992380866 on tip 7c6039f1e68483cbc1a206e7745a32830c4429db failed only this node in job test (7): AssertionError assert 3 == 2 on `len(calls)` after reopen. The rest of that shard was 6780 passed, 12 skipped. Lint and the other seven test shards succeeded. On the same tip, the node passed 7/7 in isolation (`.venv/bin/python -m pytest` of that node id). No commit between the last green Master Gate (73c128074d, run 37972110667) and this tip touches this test or the plugins-browser pane sources. Fail rate: 1 CI shard failure, 0/7 local isolation. The extra catalog call is consistent with `_handle_code_update_completion` still seeing `is_mounted` and calling `_start_load` before the popped pane finishes unmounting, but that race was not reproduced locally.

---

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_cached_open.py::test_mutation_completion_after_unmount_invalidates_memo`
- **Repro:** `gh run view 37992380866 --repo sase-org/sase --log-failed`

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_cached_open.py::test_mutation_completion_after_unmount_invalidates_memo`
- **Repro:** Master Gate sharded `just test` (shard 7/8, 3 xdist workers)

Master Gate run 37992380866 on tip 7c6039f1e68483cbc1a206e7745a32830c4429db failed only this node in job test (7): AssertionError assert 3 == 2 on `len(calls)` after reopen. The rest of that shard was 6780 passed, 12 skipped. Lint and the other seven test shards succeeded. On the same tip, the node passed 7/7 in isolation (`.venv/bin/python -m pytest` of that node id). No commit between the last green Master Gate (73c128074d, run 37972110667) and this tip touches this test or the plugins-browser pane sources. Fail rate: 1 CI shard failure, 0/7 local isolation. The extra catalog call is consistent with `_handle_code_update_completion` still seeing `is_mounted` and calling `_start_load` before the popped pane finishes unmounting, but that race was not reproduced locally.

## Notes

[2026-10-09T23:05:13Z · sase-1io.7.6.land--1] RETRY FAILED (sase-1io.7.6 land, 2026-10-09). The one allowed failed-job rerun is Master Gate run 37992380866 itself. It completed failure. Job test (7) (114037001014) failed only tests/ace/tui/test_plugins_browser_pane_cached_open.py::test_mutation_completion_after_unmount_invalidates_memo again: AssertionError assert 3 == 2, 1 failed, 6780 passed, 12 skipped. The other seven test shards and lint succeeded. Do not rerun this node. The release is blocked, so the follow-up child epic of sase-1io.7.6 will fix the root cause in _handle_code_update_completion (is_mounted stays true after pop_screen under shard load, so _start_load records the extra catalog call) instead of leaving it as a flake. Note that you are fixing this bead; do not file a duplicate.

[2026-10-10T13:25:18Z · sase-1io.7.6.land] OWNED FIX: sase-1io.7.6 is proposing a child phase mount-race to fix the root cause in _handle_code_update_completion (unchanged-success path calls _start_load when is_mounted stays true after pop_screen). Do not file a duplicate. The latest completed Master Gate 38053026930 did not fail this node; the twice-failed run 37992380866 still stands. The phase will note this bead when it lands the fix.

[2026-10-10T13:33:58Z · sase-1io.7.6.4.1] Root cause fix in progress: phase sase-1io.7.6.4.1 (mount-race) is gating the unchanged update-completion catalog reload on the pane still being the presented screen, instead of trusting is_mounted alone. No duplicate needed.

[2026-10-26T17:59:37Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 68466146bf (10-10, sase-1io.7.6.4.1 mount-race) skips the unchanged-completion catalog reload once the pane is popped, the root cause named in notes #2/#3; last failure 10-08.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ja: test_mutation_completion_after_unmount_invalidates_memo sees an extra catalog load under Master Gate [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1io.7.6.4.1][1] | check flake bead before noting root-cause fix | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1io.7.6.4.1/README.md

<!-- sase:referenced-by:end -->
