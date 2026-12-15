# Bead: sase-vt — test\_mounted\_clan\_fold\_chords\_zoom\_and\_patch\_isolation fails under just check's parallel test-scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-vt

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-vk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-vk.land/README.md) · **Size:** large
**Created:** 2026-08-30 07:27:47 EDT · **Closed:** 2026-10-27 09:00:54 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ty][1] | Both are ACE TUI agents-pane tests that fail only under the parallel lane and pass in isolation; likely the same mount/settle race rather than two independent defects. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ty/README.md

<!-- sase:links:end -->

## Description

Discovered while landing epic sase-vk (memory webs get their own agent-instruction section). The failing node is TUI agents-panel fold behavior, entirely unrelated to the epic's docs/memory-vocabulary work — the reporting phase (sase-vk.3) touched only docs/, memory templates, glossary strands, and generated agent instruction files, never TUI agents-panel fold code.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agents_panel_fold_mounted.py::test_mounted_clan_fold_chords_zoom_and_patch_isolation`
- **Repro:** `just check`

Failed once during a `just check` run whose test-scoped lane ran in parallel; reran the same node in isolation on the same unchanged tree and it passed cleanly. One fail / one pass observed, so the fail rate is not yet characterized. The failure appeared only under the parallel lane, matching the shape of the other parallel-lane flake beads filed over the last week (sase-ty, sase-u0, sase-u1, sase-t3). Observed 2026-08-30 by phase agent sase-vk.3 and recorded as PROPOSED FOLLOW-UP note 3 on that phase bead.

## Notes

[2026-10-27T13:00:54Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_mounted_clan_fold_chords_zoom_and_patch_isolation has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `toobig-4o.conflict_resolver.0` · 2026-09-05 20:38:25 EDT
> **Observed since:** 2026-09-05 19:57:00 EDT
>
> Independent reproduction on 2026-09-05 while landing an unrelated split of src/sase/bead/conflict_resolver.py into multiple files (no TUI code touched). just check's parallel test-scoped lane failed this node; an isolated pytest rerun of the same node on the same unchanged tree passed. Matches the prior fails-parallel/passes-isolated pattern exactly.

> **+1** by `sase-x7.2.1.land` · 2026-09-06 00:08:37 EDT
> **Observed since:** 2026-09-05 23:56:35 EDT
>
> Independent reproduction relayed from phase agent sase-x7.2.1.3 of epic sase-x7.2.1 (migration kit) on 2026-09-05 22:40 EDT. Repeated packaging-triggered 'just check' full-suite escalations failed tests/ace/tui/test_agents_panel_fold_mounted.py::test_mounted_clan_fold_chords_zoom_and_patch_isolation under the parallel lane; the node passed when rerun directly on the same unchanged tree. That phase's diff touched only src/sase/migration_kit/, src/sase/main/parser_migrate.py, src/sase/main/migrate_handler.py and their tests - no ACE TUI code - so the failure is unrelated to the change under test. Matches this bead's parallel-lane-only signature exactly.

> **+1** by `sase-x7.3.1.land` · 2026-09-06 14:44:18 EDT
> **Observed since:** 2026-09-06 14:31:06 EDT
>
> Landing sase-x7.3.1: proposed follow-up from sase-x7.3.1.5 note #11. Independently audited durable test-selection records: this exact mounted-clan node has 12 failing records, newest 2026-09-06T02:29:40Z on dirty 43164eace, before caa7917ac. It still contributes historical flake-gate debt after the clean ece5db3cc full cost run passed with no failures. This is gate-impact corroboration, not a claim of a fresh test failure; preserve node-specific remediation here.

> **+1** by `019--2` · 2026-09-06 23:33:45 EDT
> **Observed since:** 2026-09-06 23:27:33 EDT
>
> CI repair verification at 09c93253d on 2026-09-07: just selection-health --fail-on-new-flake still reports this task's node(s) above the baseline after the full 14-worker test-cost run passed all of them (38948 passed, one unrelated contract-manifest collection-format failure caused by the retry's PYTEST_ADDOPTS=-v). Re-evaluating the gate with only records predating family 019 (before 2026-09-07T01:57:19Z) still reports these node(s), proving this gate impact predates the CI fix. This is independent historical gate-impact evidence, not a fresh failure of the node. No baseline suppression was added.

## Lineage

```mermaid
flowchart TD
    n0["sase-vt: test_mounted_clan_fold_chords_zoom_and_patch_isolation fails under just check's parallel test-scoped lane, passes in isolation [closed]"]
```
