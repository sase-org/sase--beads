# Bead: sase-1br — test\_block\_spread\_bracket\_top\_aligns flakes in isolation on a scroll-settle wait\_for timeout

[Bead Pages](../README.md) / sase-1br

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md) · **Size:** large
**Created:** 2026-09-27 18:29:48 EDT · **Closed:** 2026-10-08 11:12:07 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/close_top_ten_impact_task_beads.md][1] | Rank 9. Fix the deck scroll-settle flake. |
| related | [bead:sase-1a7][2] | Sibling deck pilot flaking in isolation on the same scroll-settle wait_for timeout; likely shared settle-wait root cause |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/close_top_ten_impact_task_beads.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1a7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_block_spread_bracket_top_aligns`
- **Repro:** `for i in 1 2 3 4 5 6; do .venv/bin/python -m pytest -q -p no:randomly tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py -k test_block_spread_bracket_top_aligns; done`

Reproduced by sase-1b2.land on master c78eb3805: 1 failure in 6 isolated serial runs (`-p no:randomly`, the failing run took 7.07s against about 2s for passes), which matches a scroll-settle wait_for timeout. sase-1b2.11 note #3 (epic sase-1b2) first saw it fail in about 1 of 3 isolated runs on the clean base tree with a 5s scroll-settle wait_for timeout, unrelated to the card-document-view extraction. It is a sibling of sase-1a7 (test_files_ctrl_j_scrolls_page_anchor_to_top), which also fails in isolation with the same scroll-settle timeout. The two may share a root cause in how deck pilots wait for the anchor scroll to settle.

## Notes

[2026-10-08T15:12:07Z · sase-1i5.7] Phase sase-1i5.7 (deck-scroll-settle). Root cause: landing target is layout-dependent and converges over frames while tests snapshotted it once (stale-snapshot 5s timeouts). Fix (tests-only, no product change, no timeout raised): shared wait_for_anchor_scroll helper (tests/ace/tui/widgets/decks/_deck_settle.py) re-reads the live target per poll and requires scroll==same-target on 2 consecutive settles; converted all 7 snapshot waits in test_deck_block_spread_pilot.py. Verified: test_block_spread_bracket_top_aligns 30/30 isolated serial (-p no:randomly); sibling test_scroll_derived_cursor_and_streaming_stays 30/30; full block-spread file 7/7 under -n 6 parallel load; sase tool run check verdict no_new_failures (run d9b7981b3f67aa393acfe7f6d88dc6f5). Immediate-scroll product variant tried and reverted (synchronous watcher re-derivation clobbers explicit steps). Residual: sase-1a7 node unverifiable in this workspace (pre-existing content-layout wire schema-5 env error, identical on clean tree, recorded as PROPOSED FOLLOW-UP on sase-1i5.7).

## +1 Evidence

> **+1** by `sase-1es.land` · 2026-10-02 23:45:18 EDT
> **Observed since:** 2026-10-02 23:25:22 EDT
>
> Relayed by sase-1es.land from sase-1es.2 note #2 (2026-10-02): test_block_spread_bracket_top_aligns failed in a 16-minute loaded-host just check run. It passed standalone on both the clean base and the phase tree. The pager scan/leak changes do not touch deck widgets.

> **+1** by `sase-1g4.land` · 2026-10-05 20:19:02 EDT
> **Observed since:** 2026-10-05 19:59:23 EDT
>
> Relayed by sase-1g4.land from sase-1g4.3 note #1 (2026-10-05): test_block_spread_bracket_top_aligns failed in joined check 1102cfa09a546d83487d5c4f30e03d3a under the full parallel lane amid a DuplicateIds teardown cascade, then passed in isolation on the same tree (1 passed). sase-1g4.3 touched no deck widgets.

> **+1** by `sase-1h7.land` · 2026-10-08 01:18:38 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> Relayed from sase-1h7.3 note #6 (2026-10-07, loadavg ~40): tests/ace/tui/widgets/decks/test_deck_block_spread_pilot.py::test_block_spread_bracket_top_aligns hit the 5s pilot scroll_y settle timeout under the full suite and passed in isolation on both the phase tree (3.6s) and the clean base (2.35s). sase-1h7.9 note #3 saw deck_block_spread fail and pass on re-run again.

## Lineage

```mermaid
flowchart TD
    n0["sase-1br: test_block_spread_bracket_top_aligns flakes in isolation on a scroll-settle wait_for timeout [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.final][3] | Check task_type_fields locator values used by triage owner matching | 1 |
| read-by | [agent:research.3y.grk][4] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-1es.land][5] | Check whether sase-1es phase follow-ups duplicate this task | 1 |
| read-by | [agent:sase-1i5.7][6] | Need defect repro and evidence for deck-scroll-settle phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i5.7/README.md

<!-- sase:referenced-by:end -->
