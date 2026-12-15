# Bead: sase-1cm — Update launch test mocks for origin argument

[Bead Pages](../README.md) / sase-1cm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ck.4.1.land.md) · **Size:** medium
**Created:** 2026-09-29 15:06:27 EDT · **Closed:** 2026-10-01 13:27:22 EDT

## Previously Closed

> ↺ Closed 2026-09-29T22:23:22Z · done
>
> (none)
>
> Reopened 2026-10-01T04:33:04Z by a +1 from @toobig-6k.prompt_input_bar_g_prefix_actions.0--5

## Description

On c2aec595c8, tests/test_partial_launch_cleanup.py::test_launch_query_rolls_back_partial_multi_prompt_launch fails because fail_launch lacks origin; tests/test_bead/test_cli_work_cleanup_confirm.py::test_yes_still_prompts_for_cleanup_but_skips_launch_prompt fails because _seed_live_collision mock lacks origin. Phase notes report 22 test_cli_work failures and 2 errors with the same clean-tree family. Update launch mocks across affected tests without weakening launch assertions, then run the family.

---

\## CI failure

- **Node:** `tests/test_partial_launch_cleanup.py::test_launch_query_rolls_back_partial_multi_prompt_launch`

Both representative nodes fail deterministically in focused serial runs on current clean HEAD with the same unexpected origin keyword TypeError.

## Notes

[2026-09-29T22:23:22Z · sase-1cj.land] Resolved by 8c38eb6a9a (fix(master-gate): 'Update stale origin-kwarg test fakes/assertions across launch seams'). Verified by the sase-1cj land agent on HEAD 4fce27e507: tests/test_partial_launch_cleanup.py + tests/test_bead/test_cli_work_cleanup_confirm.py 16 passed, and the whole tests/test_bead cli_work + partial_launch family 277 passed with no origin TypeError. The origin kwarg came from sase-1cj.2 (eaa4aa4aa7).

[2026-10-01T17:27:22Z · 0uw] Verified: tests/test_partial_launch_cleanup.py, test_force_reuse_launch_seam_rejection.py and sibling consume tests pass; fakes accept **kwargs and assert targeted call args.

## +1 Evidence

> **+1** by `toobig-6k.prompt_input_bar_g_prefix_actions.0--5` · 2026-10-01 00:33:04 EDT
> **Observed since:** 2026-10-01 00:33:04 EDT
>
> Recurrence on HEAD 8fdead6466 (2026-10-01), tree contains resolving commit 8c38eb6a9a: tests/test_partial_launch_cleanup.py::test_launch_query_rolls_back_partial_multi_prompt_launch fails deterministically (isolated serial run) with TypeError: fail_launch() got an unexpected keyword argument 'history_text' from src/sase/main/query_handler/_launch.py:330. New kwarg landed in ce0f61846c after this bead closed; the fail_launch mock needs history_text added the same way origin was. Unrelated to the g-prefix split: git blame attributes the kwarg to ce0f61846c, and neither the test nor _launch.py references g_prefix.

> **+1** by `sase-1dq.land` · 2026-10-01 06:23:32 EDT
> **Observed since:** 2026-10-01 06:07:02 EDT
>
> Recurrence on clean master 0abe894140 (sase-1dq land verification; proposed by sase-1dq.8--1): tests/test_partial_launch_cleanup.py::test_launch_query_rolls_back_partial_multi_prompt_launch fails with TypeError fail_launch() got an unexpected keyword argument 'history_text', and tests/test_force_reuse_launch_seam_rejection.py (test_plain_sase_run_without_request_sidecar_still_rejects_forced_reuse, test_sidecar_without_authorization_still_rejects_forced_reuse) fail on assert {'origin': ..., 'history_text': None} == {'origin': 'typed'} — same stale-launch-mock family, now for the history_text kwarg. Unrelated to sase-1dq (no next-word code on these paths).

## Lineage

```mermaid
flowchart TD
    n0["sase-1cm: Update launch test mocks for origin argument [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.34.final][1] | Confirm status of master CI repair beads for consolidated research report | 1 |
| read-by | [agent:research.34.grk][2] | Map current Master Gate lint and test failures to existing CI beads | 2 |
| read-by | [agent:sase-1cq.3][3] | checking whether pre-existing check failure is already tracked | 1 |
| read-by | [agent:sase-1dq.land][4] | Need the candidate report to judge duplicate of sase-1dq follow-up failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cq.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md

<!-- sase:referenced-by:end -->
