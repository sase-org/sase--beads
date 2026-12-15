# Bead: sase-1bq — test\_open\_action\_opens\_overlay\_on\_stash\_with\_trash\_count pins the old 20-row trash limit after 919ba740e raised it to 100

[Bead Pages](../README.md) / sase-1bq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1b2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md) · **Size:** small
**Created:** 2026-09-27 18:29:35 EDT · **Closed:** 2026-10-26 13:54:25 EDT

## Description

\## CI failure

- **Node:** `tests/ace/tui/actions/test_prompts_overlay_entry_points.py::test_open_action_opens_overlay_on_stash_with_trash_count`

Confirmed true failure, not a flake. On master c78eb3805, tests/ace/tui/actions/test_prompts_overlay_entry_points.py::test_open_action_opens_overlay_on_stash_with_trash_count fails deterministically in isolation at line 117: `assert modal._trash_limit == 20` gets 100.

Root cause: 919ba740e6 ("prompts overlay split-button stash tab with trash view, @@ pop-newest, and 100-row trash", agent bbugyi200.apollo.28, no bead) raised PromptsModal's default trash_limit to 100 (src/sase/ace/tui/modals/prompts_modal.py:128). This test still pins the old 20. Fix: update the assertion to the new default, or better, assert against the constant the open action passes, so the test tracks the product default. Check that the open action's trash-count wording still matches the 100-row limit.

Proposed as a clean-base failure by sase-1b2.19 note #4 (epic sase-1b2). Filed by sase-1b2.land.

## Notes

[2026-10-26T17:54:25Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. test_open_action_opens_overlay_on_stash_with_trash_count passes on HEAD (focused run, -p no:randomly); the 20 vs 100 trash-limit pin is resolved.

## +1 Evidence

> **+1** by `sase-1bn.land` · 2026-09-28 00:15:26 EDT
> **Observed since:** 2026-09-27 23:29:44 EDT
>
> Independent repro by sase-1bn.land: _trash_limit 100 != 20 at both pre-sase-1bn base b9cfa7386 and master 52f7351ae, serial; unrelated to the node-rail epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bq: test_open_action_opens_overlay_on_stash_with_trash_count pins the old 20-row trash limit after 919ba740e raised it to 100 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md

<!-- sase:referenced-by:end -->
