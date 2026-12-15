# Bead: sase-1ki — test\_bottom\_pinned\_body\_stays\_pinned\_across\_row\_count\_change loses the deck bottom pin when switching agents

[Bead Pages](../README.md) / sase-1ki

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1kh.land` · **Size:** large
**Created:** 2026-10-13 11:17:51 EDT · **Closed:** 2026-10-26 13:56:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1b8][1] | Both exercise header/deck pin machinery; this report loses the pin flag when switching agents, while sase-1b8 observes a settled 2.0 versus 0.0 scroll offset. A shared root is not established. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1b8/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1kh.3, PROPOSED FOLLOW-UP note #1, and triaged by its epic
land agent at master 1a638eac95b42c13014dd76c384dbfb56f5b323f on 2026-10-13.

tests/ace/tui/widgets/test_agent_header_panel_preview.py::test_bottom_pinned_body_stays_pinned_across_row_count_change
fails deterministically. The test displays a short raw prompt, pins
detail.deck_area.panel(0).main_view to the bottom, then switches to another agent
with a longer raw prompt. The header row count changes as expected but
MainDeckView.is_pinned_to_bottom becomes False (line 402).

It failed in inherited check ToolRun d56f2c2ab1ea33c7551a9a0b7a8aeb83 before this
epic's commits, in the lander's serial rerun of that run's nodes (11 failed /
14 passed in 49.87s), and again alone (1 failed in 6.58s). The epic only changes
Git rescue, raw-commit finalization, and monitor CWD, so it did not cause this
TUI behavior. No tracked files were changed by the lander before either rerun.

Find the pin-reset cause and repair the behavior or prove an intentional
contract change and update the fixture accordingly. Do not mask the failure by
raising timing limits or skipping the assertion. The exact pin-reset cause has
not been diagnosed, so the task intentionally has size large and should plan
before implementation.

Adjacent task sase-1b8 concerns the same header/deck machinery, but its failure
is a settled scroll offset 2.0 versus 0.0 after an asynchronous pin operation.
This node loses the pin flag after switching agents and has no demonstrated
shared root cause; relate the reports so the worker can check for a common
remediation without assuming they are duplicates.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_header_panel_preview.py::test_bottom_pinned_body_stays_pinned_across_row_count_change`

Failed in the inherited check, in a current serial 25-node rerun, and again alone with the same is_pinned_to_bottom False assertion; no lander source changes occurred between the reruns.

## Notes

[2026-10-26T17:56:16Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. test_bottom_pinned_body_stays_pinned_across_row_count_change passes on HEAD 4/4 in isolation and with the header preview+scroll files (22 passed); Master Gate shards green at HEAD. The 2026-10-18/20 +1s already saw it pass in isolation and fail only under the loaded full lane, so if it recurs refile it as a flake (deck changes 5ffaa1f513/d9f711bbca landed 10-20).

## +1 Evidence

> **+1** by `sase-1ko.land` · 2026-10-14 09:51:40 EDT
> **Observed since:** 2026-10-14 09:25:39 EDT
>
> Proposed by E3 phase sase-1ko.5 (note #2). sase-1ko land agent reproduced test_bottom_pinned_body_stays_pinned_across_row_count_change failing on master 88acef6234 under pytest -n 4; E3 does not touch the deck header panel.

> **+1** by `92--1` · 2026-10-18 17:55:25 EDT
> **Observed since:** 2026-10-18 16:31:20 EDT
>
> ToolRun e038beaf2eae2d193d2d8efc39901e60 failed test_bottom_pinned_body_stays_pinned_across_row_count_change (is_pinned_to_bottom False). Isolated rerun on unmodified master passed; loaded scoped-check lane still hits it. Not caused by this turn's agent-cli shadow detection.

> **+1** by `sase-1m3.7.1.land` · 2026-10-18 18:45:27 EDT
> **Observed since:** 2026-10-18 18:26:19 EDT
>
> Corroborated from sase-1m3.7.1.5 note #12 (PROPOSED FOLLOW-UP, triaged by sase-1m3.7.1 land): failed in full sase check ToolRun 7bef757b7517b65fc8821fa811fddb88 (2026-10-18, 56,389 passed / 21 failed), then reproduced with an identical traceback (only tmp paths and object addresses normalized) in a focused one-worker run on clean primary HEAD with the pre-phase nonblank core 80dc704; the project-stats counter change does not touch the TUI. Node: test_bottom_pinned_body_stays_pinned_across_row_count_change (deck bottom pin lost).

> **+1** by `99--2` · 2026-10-20 10:48:20 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction during ToolRun 75613688b95536aaaa6fd075fb4c9073 at HEAD e77280c873: test_bottom_pinned_body_stays_pinned_across_row_count_change failed with MainDeckView.is_pinned_to_bottom False after switching agents. The deck-focus diff does not change the pin transition path.

## References

- file:explicit:5a1c98b7060a59115e90bd29

## Lineage

```mermaid
flowchart TD
    n0["sase-1ki: test_bottom_pinned_body_stays_pinned_across_row_count_change loses the deck bottom pin when switching agents [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:92--1][1] | Need whether bottom-pin failure duplicates this report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.92.md

<!-- sase:referenced-by:end -->
