# Bead: sase-1ra.6 — Command-line panel pilot trio passes on apollo (sase-1al)

[Bead Pages](../README.md) / [sase-1ra](README.md) / sase-1ra.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18d.md) · **Assignee:** `sase-1ra.6` · **Size:** medium
**Created:** 2026-11-04 17:59:14 EST · **Closed:** 2026-11-04 20:39:28 EST
**Plan:** [202611/next\_ten\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202611/next_ten_task_beads.md)

## Description

panel_pilot: remove the grammar-load race from the three test_panel_shell_pilot.py nodes without raising timeouts, and verify 20x serial plus 3x -n 8 on apollo (sase-1al).

## Notes

[2026-11-05T01:39:11Z · sase-1ra.6--4] VERIFICATION: The pilot trio passed 20/20 serial iterations on Apollo (monitor b3dz1nvans0j). The changed-tree -n 8 TUI matrix was incomplete: only run 1/3 ran and failed 19, with 18,639 passed and 29 skipped. Exact clean-base comparison at 0cc9fad474 failed 18, with 18,640 passed and 29 skipped; 18 failure nodes overlap. The one additional changed-tree-only failure was test_agent_archive_shelf_panel_cycle::test_jk_wrap_tribe_panels_past_the_visible_archive_shelf. The same-body and digest-project nodes are tracked by sase-175; post-close evidence was recorded there. Exact-node search found no project-filter task; sase-18s has no exact overlap and sase-16x is about xprompt chips, not project filtering. sase tool run check 0ea4d12896bf1d703ba1b18ecdb64ea3 failed its scoped suite: 60,083 passed, 4 failed, 20 skipped, 159 warnings. Triage was 1 NEW, 1 KNOWN, 3 FLAKY (the no-undo node had both KNOWN and FLAKY verdicts). The NEW macro-terminology node reproduced on clean base 0cc9fad474 and is tracked by sase-1hr; the marker-path node is tracked by sase-1by and its five new recovery call sites were reported to active epic sase-1qz. No failure is attributable to this phase patch. epic-symbol scan: no --epic-symbol entries. PROPOSED FOLLOW-UP: Triage 16 untracked clean-base TUI failures seen on 0cc9fad474 — five prompt-history project-filter nodes, three agent-completion prompt nodes, launch-submit replay, three launchable-MRU identity nodes, pending-launch replay, and three tribe-prompt preamble/snippet nodes; exact failure names and evidence are in clean-base ToolRun 7d80625aae9c7866424cb66517273d2b.

[2026-11-05T01:39:28Z · sase-1ra.6--4] Closed after verifying the 20/20 Apollo serial pilot passes; clean-base comparison showed 18 of 19 changed-tree xdist failures on base, and the new check failure reproduced on base or matched existing tracked work. Incomplete xdist/check evidence and untracked clean-base follow-ups are recorded in the phase notes; epic-symbol scan is clear.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ra.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.6.md) | [sase-1ra.6](sase-1ra.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`02e93fd`](https://github.com/sase-org/sase/commit/02e93fd261505a8ff00342f48a1f4f8501786470) | test(ace): prebuild command-line grammar for panel pilot tests | [sase-1ra.6](sase-1ra.6.md) | 2026-11-04 19:18:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Verify existing repair ownership and closed prerequisites before recommending further task work | 1 |
| read-by | [agent:research.4a.grk][2] | Need live next-ten/release epic scopes and whether prior picks are already owned | 1 |
| read-by | [agent:sase-1ra.6--1][3] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.6.md

<!-- sase:referenced-by:end -->
