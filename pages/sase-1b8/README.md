# Bead: sase-1b8 — test\_expanded\_overflowing\_header\_claims\_half\_page\_scroll fails: deck pin settles at 2.0 after the sync read

[Bead Pages](../README.md) / sase-1b8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ab.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.land.md) · **Size:** large
**Created:** 2026-09-27 08:33:23 EDT · **Closed:** 2026-10-26 13:54:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ki][1] | Both exercise header/deck pin machinery; this report loses the pin flag when switching agents, while sase-1b8 observes a settled 2.0 versus 0.0 scroll offset. A shared root is not established. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ki/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/widgets/test_agent_header_panel.py::test_expanded_overflowing_header_claims_half_page_scroll`
fails deterministically: `assert 2.0 == 0.0` at test_agent_header_panel.py:703.

sase-1ab.4 note #4 diagnosed it: `pin_to_bottom` applies asynchronously while the test
reads the deck scroll offset synchronously, and the pinned deck then follows to 2.0. The
deck/pin machinery dates from the sase-19x card-block work. Decide whether the test
should wait for the pin to settle or whether the header's half-page scroll claim is
genuinely wrong, then fix the test or the behavior.

Reported independently by sase-1ab.2 note #3, sase-1ab.4 note #4, and sase-1ab.7 note #2
(all on clean base trees). Reproduced again by the sase-1ab land agent at sase master
7b20f4c1c in the full fast suite and in a serial rerun. Not caused by the turn rename.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_header_panel.py::test_expanded_overflowing_header_claims_half_page_scroll`

Fails the same way (assert 2.0 == 0.0) in the parallel full suite, a serial rerun, and three earlier clean-base runs by separate agents.

## Notes

[2026-10-26T17:54:02Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The test moved to tests/ace/tui/widgets/test_agent_header_panel_scroll.py:45, and test_expanded_overflowing_header_claims_half_page_scroll passes on HEAD (1 passed, -p no:randomly); Master Gate fast suite green at HEAD.

## +1 Evidence

> **+1** by `sase-1b1.land` · 2026-09-27 14:43:46 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1 land agent: fails deterministically (assert 2.0 == 0.0 at test_agent_header_panel.py:703, main-scroll scroll_y 2) on master 372ecc97c3 in the escalated full lane (tool run 81ef0cb11e86e4cdaaa8b70cfeb11615) and in a focused serial rerun. It fails the same way on a pre-deck-views worktree (9c4d104aff~1), so the deck-views badge and view-policy work did not cause it. sase-1b1.4 note #4 recorded the same pre-existing failure.

> **+1** by `sase-1b2.land` · 2026-09-27 18:26:03 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Independent repro by sase-1b2.land on master c78eb3805: tests/ace/tui/widgets/test_agent_header_panel.py::test_expanded_overflowing_header_claims_half_page_scroll fails deterministically in isolation. Proposed as a clean-base failure by sase-1b2.9 note #4 and sase-1b2.19 note #4 (epic sase-1b2); not caused by that epic (it failed before the epic's header-chip phase landed).

> **+1** by `sase-1bc.6.1.land` · 2026-09-27 20:01:10 EDT
> **Observed since:** 2026-09-27 19:11:12 EDT
>
> Independent reproduction by sase-1bc.6.1.land at master 5db68f77f2: serial pytest of tests/ace/tui/widgets/test_agent_header_panel.py (with test_agent_completion/keymaps_e2e/timezone_guard in the same run) fails test_expanded_overflowing_header_claims_half_page_scroll. Also proposed as a clean-base failure by sase-1bc.6.1.2 note #3 and sase-1bc.6.1.4 note #1 (reproduced there with the epic's changes stashed); the agent-tabs epic touched no header-panel files.

> **+1** by `sase-1bn.land` · 2026-09-28 00:14:56 EDT
> **Observed since:** 2026-09-27 23:29:44 EDT
>
> Independent repro by sase-1bn.land: fails identically (deck scroll_y 2.0 != 0.0) at pre-sase-1bn base b9cfa7386 and at master 52f7351ae, serial -o addopts=''; not caused by the node-rail epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1b8: test_expanded_overflowing_header_claims_half_page_scroll fails: deck pin settles at 2.0 after the sync read [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md

<!-- sase:referenced-by:end -->
