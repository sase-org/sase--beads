# Bead: sase-dl — Diagnose recurring widespread ACE PNG baseline drift

[Bead Pages](../README.md) / sase-dl

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-d9.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-d9.land/README.md)
**Created:** 2026-08-01 12:01:17 EDT · **Closed:** 2026-08-12 14:06:55 EDT

## Previously Closed

> ↺ Closed 2026-08-02T14:43:42Z · canceled
>
> No longer reproducible on master 5143cb981: just test-visual reports 405 passed, 1 skipped, against the reported 264/401 and 307 failing snapshots. The representative node test_axe_generated_instance_warning_png_snapshot passes.
>
> Reopened 2026-08-12T16:09:00Z by a +1 from @sase-jx.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-l8][1] | retired broad-drift umbrella containing the prior clean-master reproduction and the ambient Plans-provider diagnosis for this exact node. |
| related | [bead:sase-l9][2] | retired broad-drift umbrella; this task narrows the work to one reproducible six-node signature. |
| related | [bead:sase-la][3] | retired broad-drift umbrella; this task isolates the one PreviewPanel node whose siblings pass. |
| related | [bead:sase-ma][4] | retired broad ACE PNG drift umbrella. This new task is intentionally narrower: one Models panel effort-picker snapshot with repeatable 111-pixel local drift, not the broad multi-surface renderer/provider drift tracked and canceled on sas... |
| related | [bead:sase-nq][5] | closed broad renderer/harness drift record; this task is intentionally one deterministic Models-panel node with a distinct 578/564-pixel signature and durable diff evidence. |
| related | [bead:sase-ny][6] | retired broad ACE PNG baseline-drift umbrella, closed 2026-08-12 as deprioritized renderer/font/environment variance. Read its close reason before working this: it is the class this bead is deliberately NOT, and its instruction is to reo... |
| related | [bead:sase-ph][7] | retired/canceled umbrella for broad ACE PNG baseline drift. This bead is explicitly NOT that: the diff is a two-word text change in one badge, not a repo-wide antialiasing signature. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l8/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l9/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-la/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ma/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nq/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ph/README.md

<!-- sase:links:end -->

## Description

Discovered while landing epic sase-d9 on master 624db9a9f; follow-up to canceled broad-drift beads sase-bl, sase-c5, and sase-c6. `just check` passed every static gate and 24,990 tests but failed 307 visual snapshots; a dedicated `just test-visual` run failed 264/401 snapshots. The representative node tests/ace/tui/visual/test_ace_png_snapshots_axe_editor.py::test_axe_generated_instance_warning_png_snapshot reproduces alone with 5,256 changed pixels (4,535 material), so this is not only xdist contention. Diagnose shared baseline/runtime drift and update renderer setup, code, or only confirmed-intentional goldens. The sase-d9 epic hint-mode PNG passes in isolation, so do not attribute the broad drift to clan hints without new evidence.

## Notes

[2026-08-13T11:42:34Z · z2] OBSERVATION: On 2026-08-13 during unrelated tribe-description hint verification, just test-visual failed broadly with 207 failed, 449 passed, 1 skipped. Representative mismatches include changespec_initial_120x40 (4,748 changed / 4,594 material pixels) and axe_add_chooser_120x40 (4,758 changed / 4,173 material pixels), with 236 summary artifacts under .pytest_cache/sase-visual. The local diff touches only src/sase/ace/tui/widgets/prompt_panel/_agent_display_tribe_header.py, tests/ace/tui/widgets/test_agent_display_tribe.py, and docs/ace.md; the failures span many unrelated ACE surfaces, so this matches the closed broad drift pattern. Not reopening because the close reason limits +1 reopening to drift that reaches a normal landing gate.

[2026-08-13T12:46:06Z · z6] OBSERVATION (2026-08-13, artifacts_files_highest_digit tale): Reproduced the same broad just test-visual drift while implementing sase/repos/plans/202608/artifacts_files_highest_digit.md (207 failed, 449 passed, 1 skipped on both a clean master checkout and my working tree — confirmed via git stash A/B comparison, so my change introduces zero new visual regressions). New diagnostic detail beyond today's earlier z2 note: at least one failure (test_artifacts_beads_populated_png_snapshot) is not font/AA drift — the checked-in golden PNG shows a fixed-only Artifacts strip (1 Stitches/2 Patches/3 BEADS/4 Files, zero document-provider tabs), while the actual render (on both master and my branch) includes a 'Plans' provider tab. That means this golden's visual-harness project fixture has drifted independently of any digit-numbering or provider-ordering code change. Not reopening per the close reason (test-visual doesn't gate just check/just check-full here either); leaving this note for whoever eventually does the scoped harness-determinism investigation.

[2026-08-13T12:56:29Z · z7] OBSERVATION (2026-08-13, model_alias_pool_fairness tale): just test-visual reproduced the same broad ACE PNG drift pattern: 207 failed, 449 passed, 1 skipped. Representative failures include models_panel_duration_picker_120x40 (2,570 changed / 2,194 material pixels) and alias_overrides_indicator_single_120x40 (4,748 changed / 4,594 material pixels), and the failure list spans unrelated panels, prompt highlighting, project selectors, preview panels, and model-panel modals. The local diff touches LLM model-alias resolution/invocation metadata, docs, and focused tests; the breadth and prior identical 207-failure observations match this closed broad-drift record. Not reopening per the close reason because the PNG visual suite is outside the normal just check/just check-full landing gate.

[2026-08-16T04:48:24Z · sase-m6.6.1.6] OBSERVATION (2026-08-16, patch_inline_filter_bar_1 verification): Before scoped Patch visual cleanup, a full just test-visual run failed broadly with 414 failed, 273 passed, 1 skipped. The failures spanned unrelated ACE visual surfaces; targeted Patch/Help/onboarding goldens were then inspected, intentionally updated, and the focused visual subset passed 13/13. This recurrence matches the closed broad ACE PNG drift pattern and is not reopening per the close reason because the PNG suite still does not gate just check/check-full.

[2026-08-16T13:43:47Z · 03c] OBSERVATION (2026-08-16, recover_artifacts_conformance_phase verification): just test-visual failed broadly with 282 failed, 408 passed, 1 skipped while the local diff only touched Artifacts action availability, contract conformance tests, a notes fixture, and docs. Representative inspected samples: artifacts_plans_populated_120x40 shows old committed banner-row glyphs versus current shared grouping banner rows; agents_clan_panel_epic_hints_120x40 is unrelated to Artifacts and differs in the top-right provider badge (CODEX visual-snapshot-model vs CLAUDE opus) and footer casing. This matches the closed broad PNG drift pattern and remains outside just check/check-full gates, so not reopening per close reason. Evidence: file:explicit:6ed8699ebaa384bbcf3528af

[2026-08-16T13:54:12Z · 03b] OBSERVATION (2026-08-16, proc_ownership_closeout): just test-visual failed 282/690 with a shared header-chrome signature, not a Procs-pane content change. Representative diffs are CLAUDE(opus) vs CODEX(visual-snapshot-model) in the top-bar model chip plus Search Query » vs /query presentation (y=67-176). config_center_procs_tab list-body crop is 0 changed pixels, so the session-worker overlay in this closeout did not alter rendered proc rows. Not reopening per the close reason: PNG visual is outside just check / just check-full, and this matches the retired broad-drift pattern rather than a landing-gate regression. No goldens updated.

## +1 Evidence

> **+1** by `sase-jx.land` · 2026-08-12 12:09:00 EDT
> **Observed since:** 2026-08-12 12:09:00 EDT
>
> Independent post-close recurrence from landing bead sase-jx on master 4fafb6a8c after just install rebuilt sase-core-rs 0.26.3: 'just test-visual -k axe' failed exactly 11/32 selected cases (21 passed, 1 skipped), all in tests/ace/tui/visual/test_ace_png_snapshots_axe_editor.py. Representative constrained-width mismatch changed 4,758/809,216 pixels (4,173 material); the other 10 failures share the same 4,758/4,173-pixel drift signature. The overrun feature's two new PNGs and other AXE cases passed, and the proposing phase sase-jx.4 had independently reproduced the same failures on a clean master tree.
>
> **References:** file:explicit:8668b25f99aed578e9b544a7

## References

- file:explicit:8668b25f99aed578e9b544a7
- file:explicit:6ed8699ebaa384bbcf3528af

## Lineage

```mermaid
flowchart TD
    n0["sase-dl: Diagnose recurring widespread ACE PNG baseline drift [closed]"]
```
