# Bead: sase-1vf — test\_getter\_never\_starts\_thread\_after\_warmup races its own live config-token revalidator

[Bead Pages](../README.md) / sase-1vf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vb.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md) · **Size:** medium
**Created:** 2026-11-26 12:40:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-t6][1] | Same live config-token refresh thread subsystem; sase-t6 is the leak detector's thread-snapshot self-test flake, a different node |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t6/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_config_cache_token.py::test_getter_never_starts_thread_after_warmup`
- **Repro:** `just test-cost (CI Telemetry) / PR CI; serial: .venv/bin/python -m pytest tests/test_config_cache_token.py::test_getter_never_starts_thread_after_warmup`

Proposed by phase sase-1vb.4 (PROPOSED FOLLOW-UP note #2) of epic sase-1vb; filed by the sase-1vb land agent.

Failed twice in independent hosted runs on 2026-11-26:
- CI on PR #319 (core-pin-ratchet branch), run 45787083765 (head fbf0071273)
- CI Telemetry test-cost, run 45787348404 on master 32b0d45935 (Python 3.13.18)

Failure, at tests/test_config_cache_token.py:429:

    now[0] += config_cache._CONFIG_TOKEN_REFRESH_INTERVAL_SECONDS + 0.01
    for _ in range(5):
        assert current_config_token() is first
    AssertionError: assert ('token', 15) is ('token', 10)

Likely root cause (code reading, not yet proven by a reproduction): the first `current_config_token()` starts the long-lived revalidator thread (the test asserts `len(starts) == 1`). That thread runs concurrently against the same patched `time.monotonic` / `_compute_current_config_token`. After the test advances `now[0]` past the refresh interval, the live revalidator can wake, see the expired token, and publish `("token", 15)` before or during the five getter reads. The getter then correctly returns the refreshed token, and the identity assertion fails. The test asserts getter behavior ("expired reads peek") while racing its own background refresher. A fix should make the revalidator unable to run during the read loop, for example by blocking it on an event the test controls as the neighboring test does with `release_refresh`. Do not loosen the assertion.

Adjacent to sase-t6 (live config-token refresh thread snapshots), but a different node and assertion. Not a duplicate.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vf: test_getter_never_starts_thread_after_warmup races its own live config-token revalidator [ready]"]
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1c9878e`](https://github.com/sase-org/sase/commit/1c9878ed205babf35c50893729285b13a0f33cac) | fix: Fix thinking panel not probing thoughts for done agents with diffs (sase-1vf) | [sase-1vf](README.md) | 2026-02-19 23:12:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vb.land][1] | links | 1 |
| read-by | [agent:sase-1vy.land][2] | Check whether these leak-detector/config-token beads were caused by or should integrate with epic sase-1vy phase 1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md

<!-- sase:referenced-by:end -->
