# Bead: sase-x6 — test\_prompt\_panel\_section\_navigation\_targets: active\_section\_identity resolves to None after document rerender

[Bead Pages](../README.md) / sase-x6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0gi--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0gi.md) · **Size:** small
**Created:** 2026-09-05 18:34:56 EDT · **Closed:** 2026-10-26 13:49:43 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xa][1] | same test file and same active_section_identity/rerender navigation-test suite; sase-x6 tracks three deterministic failures in this file while this node instead reproduces only under the parallel lane |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xa/README.md

<!-- sase:links:end -->

## Description

Confirmed true failure on master HEAD 457041681 (2026-09-05), unrelated to any in-flight change. Discovered while verifying the ratchet_core_pin plan's just check run; confirmed pre-existing via git stash of the plan's only diff (sase-core-revision.txt, a CI-only pin file with no local test effect) plus an isolated pytest run of the whole file on clean HEAD (3 failed, 17 passed - deterministic, not order-dependent).

Failing nodes:
- tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_resolve_section_at_row_still_resolves_fold_only_anchor
- tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_active_section_reconciles_across_same_document_rerender
- tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_cheap_paint_preserves_section_until_enriched_layout_returns

All three assert AgentPromptPanel.active_section_identity equals a specific section id after re-rendering an updated document (e.g. re-render with sections ONE/TWO expects active_section_identity == "two"), but it resolves to None instead.

Likely root cause (not yet proven): git log on this test file's last 3 commits shows 969c22ba0 'feat(ace): cache idle prompt-panel renders of unchanged documents' as the most recent change before 1858f7560 'fix(tui): cache prompt panel section visuals' and 71120f321 'test(ace): split prompt panel section navigation tests'. The idle-render caching in 969c22ba0 is the prime suspect for why active-section identity fails to reconcile across a rerender, since caching an unchanged-document render could suppress the active-section recomputation these tests exercise.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py::test_active_section_reconciles_across_same_document_rerender`

Deterministic: running the whole file in isolation on a clean tree (git stash applied to remove the only unrelated local diff) fails these exact 3 tests every time (3 failed, 17 passed), with no passing rerun observed.

## Notes

[2026-10-26T17:49:43Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Deterministic claim no longer reproduces: test_prompt_panel_section_navigation_targets.py (9 passed) and split-off _state.py holding the other two nodes (5 passed) pass on HEAD; tests/reproducible_flake_baseline.txt:307-309 still lists the stale pre-split node ids (cleanup when closing).

## +1 Evidence

> **+1** by `0gh--code` · 2026-09-05 19:39:41 EDT
> **Observed since:** 2026-09-05 18:16:52 EDT
>
> Independent reproduction during prompt_search_performance verification on 2026-09-05: main repo just check failed the same three tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py nodes under the escalated xdist scoped lane. Immediate direct rerun of those three node IDs on the same worktree passed (5-node rerun including the two axe failures: 5 passed), so my observation presents as parallel/order-sensitive on this tree.

> **+1** by `toobig-4o.conflict_resolver.0` · 2026-09-05 20:38:50 EDT
> **Observed since:** 2026-09-05 19:57:00 EDT
>
> Independent reproduction on 2026-09-05 while landing an unrelated split of src/sase/bead/conflict_resolver.py into multiple files (no TUI code touched, tree at master 15c6b7a00). just check's parallel test-scoped lane failed all three listed nodes plus test_get_content_height_reserve_uses_last_title_not_trailing_roster_row from the same file (that fourth node passed on an isolated rerun, unlike these three, so it is reported separately). Matches the deterministic active_section_identity==None-after-rerender failure exactly.

> **+1** by `toobig-4o.init_onboarding.0` · 2026-09-05 22:04:05 EDT
> **Observed since:** 2026-09-05 21:38:24 EDT
>
> Independent reproduction on 2026-09-05 while splitting src/sase/main/init_onboarding.py into multiple files (no TUI code touched). just check's parallel test-scoped lane failed the same three nodes deterministically; confirmed pre-existing via git stash to clean master (same 3 failed, 17 passed on isolated file run) with zero local diff.

> **+1** by `sase-x8.land` · 2026-09-05 22:31:58 EDT
> **Observed since:** 2026-09-05 22:22:47 EDT
>
> Phase sase-x8.1 PROPOSED FOLLOW-UP note #1 independently observed 3-4 failures in tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py during two unrelated full just check runs, with the failing subset varying and the file passing in isolated reruns. The three-node portion matches sase-x6's active_section_identity rerender failures; the phase's artifact-context diff did not touch prompt-panel code.

> **+1** by `sase-x7.2.1.land` · 2026-09-06 00:08:12 EDT
> **Observed since:** 2026-09-05 23:56:35 EDT
>
> Independent reproduction relayed from two phase agents of epic sase-x7.2.1 (migration kit), neither of which touched ACE TUI code. (1) sase-x7.2.1.2 on 2026-09-05 21:36 EDT: test_active_section_reconciles_across_same_document_rerender and test_cheap_paint_preserves_section_until_enriched_layout_returns fail deterministically together when tests/ace/tui/widgets/test_prompt_panel_section_navigation_targets.py runs as a file, with AgentPromptPanel.active_section_identity resolving to None instead of 'two' - exactly this bead's signature. (2) sase-x7.2.1.3 on 2026-09-05 22:40 EDT: repeated packaging-triggered 'just check' full-suite escalations failed the prompt_panel_section_navigation fold-only anchor node (test_resolve_section_at_row_still_resolves_fold_only_anchor), the third node listed here. Both phases' diffs were confined to src/sase/migration_kit/, src/sase/main/parser_migrate.py, src/sase/main/migrate_handler.py and their tests. Note: on this workspace at master 16153bf56 the whole file now passes 20/20 in isolation, so the deterministic-in-isolation claim in the original report does not reproduce here.

> **+1** by `sase-x7.3.1.land` · 2026-09-06 14:45:17 EDT
> **Observed since:** 2026-09-06 14:31:06 EDT
>
> Landing sase-x7.3.1: proposed by sase-x7.3.1.5 note #11. Independently audited the three existing prompt-panel node records: 14/14/18 failures, newest no later than 2026-09-06T02:39:18Z, all predating producer commit caa7917ac. The clean ece5db3cc full cost run passed, while historical records still keep selection-health red. Corroborating this existing three-node report with current gate impact; not asserting a new deterministic reproduction.

> **+1** by `019--2` · 2026-09-06 23:33:35 EDT
> **Observed since:** 2026-09-06 23:27:33 EDT
>
> CI repair verification at 09c93253d on 2026-09-07: just selection-health --fail-on-new-flake still reports this task's node(s) above the baseline after the full 14-worker test-cost run passed all of them (38948 passed, one unrelated contract-manifest collection-format failure caused by the retry's PYTEST_ADDOPTS=-v). Re-evaluating the gate with only records predating family 019 (before 2026-09-07T01:57:19Z) still reports these node(s), proving this gate impact predates the CI fix. This is independent historical gate-impact evidence, not a fresh failure of the node. No baseline suppression was added.

## Lineage

```mermaid
flowchart TD
    n0["sase-x6: test_prompt_panel_section_navigation_targets: active_section_identity resolves to None after document rerender [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | verify closed status before pruning baseline entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
