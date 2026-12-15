# Bead: sase-1ma — test\_disabled\_path\_resurfaces\_silenced\_once\_and\_ignores\_others fails: hardcoded 20261009 stamp is outside the 7-day healer lookback

[Bead Pages](../README.md) / sase-1ma

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1le.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.land.md) · **Size:** medium
**Created:** 2026-10-17 00:42:44 EDT · **Closed:** 2026-10-17 14:16:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1j6][1] | This test was added with the update-skew auto-restart sweep-safety contract; the fixture stamp has now aged past the healer 7-day lookback. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j6/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `tests/test_agent_auto_restart_sweep_safety.py::test_disabled_path_resurfaces_silenced_once_and_ignores_others`; `src/sase/agent/auto_restart/healer_targets.py` (`_HISTORY_LOOKBACK_SECONDS`, `resolve_pending_targets`)

Isolated reproduction (also NEW in ToolRun 42b81a5ad80031752e1be256c1e85cf7 during sase-1le landing):

\```
.venv/bin/pytest tests/test_agent_auto_restart_sweep_safety.py::test_disabled_path_resurfaces_silenced_once_and_ignores_others -q
\```

Asserts `counts == [1, 0, 0]` and gets `[0, 0, 0]`. `run_job_tick` still reports `action="disabled"`. Dumping `_collect_job_work` on the same fixture shows `full_scan True` and `targets []`.

Root cause: the fixture writes the silenced row under stamp `20261009T120000`. Healer enumeration only walks failed rows newer than `_HISTORY_LOOKBACK_SECONDS` (7 days) via `not_before_timestamp`. On 2026-10-16 that stamp is outside the window, so `resolve_pending_targets` never returns the pending-recovery row and `_resurface_for_disabled` has nothing to resurface.

Not a parallel-lane flake: it fails in isolation in 2.2s. Not caused by the sase-1le docs landing diff (that tale does not touch auto-restart).

Fix direction: give the fixture a stamp inside the lookback (relative to `now`), or freeze time in the test. Confirm other hardcoded `20261009T*` rows in the same file before they age out the same way.

The disabled-path contract (silenced pending rows resurface exactly once while auto-restart is off) is untested until this is fixed.

---

\## Bug

- **Location:** `tests/test_agent_auto_restart_sweep_safety.py::test_disabled_path_resurfaces_silenced_once_and_ignores_others; src/sase/agent/auto_restart/healer_targets.py:_HISTORY_LOOKBACK_SECONDS / resolve_pending_targets`

.venv/bin/pytest tests/test_agent_auto_restart_sweep_safety.py::test_disabled_path_resurfaces_silenced_once_and_ignores_others -q

Scoped just check fails NEW on this node once the fixture stamp ages past 7 days; auto-restart disabled-path resurface coverage is dark.

## Notes

[2026-10-17T18:16:13Z · 112--1] Fixed the disabled-path fixture to use ACE-run stamps relative to now (now-600s silenced, now-60s plain) so the pending row stays inside the 7-day healer lookback. Isolated pytest tests/test_agent_auto_restart_sweep_safety.py plus related files: 36 passed. Remaining 20261009T* stamps in that file are dummy paths or explicit heal_one targets that do not depend on scan lookback.

[2026-10-17T21:03:14Z · sase-1lh.7.5.4.3.3.land] Landing audit of sase-1lh.7.5.4.3.3 verified f2a7b802f9 expands the earlier timestamp fix to every relevant row/bundle/ledger in sweep-safety. Current module passes all 14 tests (22 with tutorial units). This task was already closed by 112--1, so no conflicting re-close is needed.

## +1 Evidence

> **+1** by `8k--1` · 2026-10-17 11:58:07 EDT
> **Observed since:** 2026-10-17 10:21:21 EDT
>
> Independent reproduction during sase-1m3.8 verification: full check 96055bc147dee311f42f3b0cf94b4346, unchanged-tree serial rerun, and clean git-archive HEAD c68a30365f616b8096e5e7ff02cd5e0b43cbca20 all reproduce this failure. All eight NEW signatures also fail on that baseline (8 failed in 8.38s), imported explicitly from its own src/sase. test_disabled_path_resurfaces_silenced_once_and_ignores_others gets [0,0,0] instead of [1,0,0] on 2026-10-17, matching the hardcoded 20261009 fixture aging outside the seven-day lookback. No project-stats change touches auto-restart.
>
> **References:** file:explicit:8d7a5979cc12fda81813545a

> **+1** by `112--1` · 2026-10-17 14:15:01 EDT
> **Observed since:** 2026-10-17 14:06:58 EDT
>
> Independent reproduction during sudo review-window landing (ToolRun 0565caed0d1ee997557a16ec01dc1ecb, isolated pytest). counts==[0,0,0] on 2026-10-17 because fixture stamp 20261009T120000 is outside the 7-day healer lookback. Fixing the fixture to use stamps relative to now so just check can land.

## References

- file:explicit:8d7a5979cc12fda81813545a

## Lineage

```mermaid
flowchart TD
    n0["sase-1ma: test_disabled_path_resurfaces_silenced_once_and_ignores_others fails: hardcoded 20261009 stamp is outside the 7-day healer lookback [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:8k--1][1] | Confirm existing reports cover the baseline auto-restart age fixture and expanded-prompt failures | 1 |
| read-by | [agent:sase-1lh.7.5.4.3.1][2] | Need auto-restart lookback bead id to cite as PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:sase-1ou.1][3] | find fixing commit for fixed-at directive | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.7.5.4.3.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
