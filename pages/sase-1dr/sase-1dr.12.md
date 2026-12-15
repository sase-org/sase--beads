# Bead: sase-1dr.12 — Unflag, document, and verify end to end

[Bead Pages](../README.md) / [sase-1dr](README.md) / sase-1dr.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3o` · **Assignee:** `sase-1dr.12` · **Size:** small
**Created:** 2026-09-30 19:09:39 EDT · **Closed:** 2026-10-01 13:35:47 EDT
**Plan:** [202609/memory\_history.md](https://github.com/sase-org/sase--plans/blob/main/202609/memory_history.md)

## Description

launch: remove the beta flag by deleting its off branches and closing the flag bead. Write the user guide and link it from the memory and pager docs. Verify the performance budgets with TUI tracing, review the complete visual golden set, and record the listed follow-ups as proposed follow-up notes.

## Notes

[2026-10-01T16:27:08Z · sase-1dr.12] PROPOSED FOLLOW-UP: Memory-as-seen-by-agent UI: Agents-tab link opening AGENTS.md at the launch snapshot, and sase memory log rows linking to the exact version read (uses capture evidence)

[2026-10-01T16:27:30Z · sase-1dr.12] PROPOSED FOLLOW-UP: Review watermark in the memory changes feed: N-new-since-you-last-reviewed per scope

[2026-10-01T16:27:47Z · sase-1dr.12] PROPOSED FOLLOW-UP: Restore-as-unpublished-draft through memory/mutation.py, never for generated subjects

[2026-10-01T16:28:11Z · sase-1dr.12] PROPOSED FOLLOW-UP: Age lens: gutter tinted by line age with labels back to the introducing version

[2026-10-01T16:28:29Z · sase-1dr.12] PROPOSED FOLLOW-UP: Plain git-file history provider for plans, skills, xprompts, research docs on the same pager seam

[2026-10-01T16:28:57Z · sase-1dr.12] PROPOSED FOLLOW-UP: Other history surfaces: path@rev refs for sase pager, side-by-side diffs at 190+ columns, per-host rendered home instruction history

[2026-10-01T16:29:14Z · sase-1dr.12] PROPOSED FOLLOW-UP: History tooling: doctor/upkeep advice for commit-graph and Git versions; decision record that the index is git-derived disposable cache (memory task bead); sase_memory_read skill text pointing agents at sase memory history -f json

[2026-10-01T16:29:38Z · sase-1dr.12] PROPOSED FOLLOW-UP: Close the section-5.5 perf gap or revise budgets (launch-measured: CLI text 3.9s vs 300ms incl ~1s startup, cold index 2.3s vs 1.5s, warm fresh 36-49ms vs 30ms, version-fetch p95 51ms vs 30ms warm-step; sase-1dr.5 note already tracked 6.5s/1.9s/0.17s)

[2026-10-01T16:29:55Z · sase-1dr.12] PROPOSED FOLLOW-UP: Pre-existing check failures reproduce identically on clean tree, tracked on epic note by sase-1dq.land: kind_coverage memory/history:at, memory_log json blob OIDs, parser help history subcommand, axe started_at marker count; symvision flags 3 unrelated tool/ unused-publics; 26 pager history/timeband goldens drift environmentally

[2026-10-01T17:34:58Z · sase-1dr.12--1] PROPOSED FOLLOW-UP: check reds verified pre-existing on clean base by stash-rerun (sase-1dr.12): show_images parser help, config_schema sidecar contract, force_reuse seam x2 (history_text kwarg from another phase), partial_launch_cleanup, artifact_audit quarantine_local_object, contract_manifest via agent_header_panel ImportError

[2026-10-01T17:35:23Z · sase-1dr.12--1] PROPOSED FOLLOW-UP: fixed launch-attributable test_registry_declines_without_factories to assert decline for unrecognized sections (memory sections always recognized post-unflag); file green 8 passed

[2026-10-01T17:35:47Z · sase-1dr.12--1] verified-unflag-memory_history-flag-lint-clean-no-epic-symbols-unit-tests-green-2-memory-panel-plus-8-picker-goldens-updated-and-pixel-verified-docs-memory_history-linked-perf-budgets-missed-and-recorded-as-follow-up

[2026-10-01T18:25:32Z · sase-1dr.12--2] PROPOSED FOLLOW-UP: rebased-tree check (tool run 5365ee94e85f547588de3684a4d779d1) had 2 failures that both pass on isolated rerun, unrelated to memory-history files, look flaky: test_busy_cluster_compacts_narrow_and_restores_wide and test_shift_tab_round_trip_preserves_trigger

## Dependencies

- **Depends on:** [sase-1dr.1](sase-1dr.1.md) ✓ · ⧖ 2026-09-30
- **Depends on:** [sase-1dr.11](sase-1dr.11.md) ✓ · ⧖ 2026-09-30
- **Depends on:** [sase-1dr.7](sase-1dr.7.md) ✓ · ⧖ 2026-09-30
- **Depends on:** [sase-1dr.9](sase-1dr.9.md) ✓ · ⧖ 2026-09-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-1dr.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.12.md) | [sase-1dr.12](sase-1dr.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f28d171`](https://github.com/sase-org/sase/commit/f28d1715850c56025ad0137352af2c0a2bfbef50) | feat(memory-history): launch unflag, user guide, and verified goldens | [sase-1dr.12](sase-1dr.12.md) | 2026-10-01 14:57:28 EDT |
