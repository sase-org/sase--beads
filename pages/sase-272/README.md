# Bead: sase-272 — test\_diff\_badge\_worker\_does\_not\_block\_loop\_pump times out on a busy gate runner

[Bead Pages](../README.md) / sase-272

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 21:47:29 EST

## Description

The test gives the diff-badge worker 0.5 seconds to start (tests/ace/tui/test_agents_diff_badge_deferred.py:522) and the heartbeat after it 0.05 seconds. On a busy CI runner the worker thread can take longer, and asyncio.wait_for then raises TimeoutError. Suggested fix: wait for both with a load-tolerant limit, and let the slow compute block until the test releases it, instead of for at most 1 second. Related: sase-129 has the same kind of failure in the loader cleanup test. Found while landing sase-252.1.8.1.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agents_diff_badge_deferred.py::test_diff_badge_worker_does_not_block_loop_pump`
- **Repro:** ``

Failed once in the Master Gate on f57d80f1ab (run 52432849207, test (1), job 162196715884) with TimeoutError at line 522. It was the only failure of 8,967 tests in that shard. The three gates before it passed. Locally the whole file passed 3 of 3 times on the same commit with 3 workers.

## Lineage

```mermaid
flowchart TD
    n0["sase-272: test_diff_badge_worker_does_not_block_loop_pump times out on a busy gate runner [open]"]
```
