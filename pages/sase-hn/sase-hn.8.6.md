# Bead: sase-hn.8.6 — Repair the Patch/stitch terminology gate and finish the test-tree sweep

[Bead Pages](../README.md) / [sase-hn.8](sase-hn.8.md) / sase-hn.8.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-hn.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-hn.8.land/README.md) · **Assignee:** `sase-hn.8.6.land--code`
**Created:** 2026-08-09 04:14:49 EDT · **Closed:** 2026-08-09 07:58:02 EDT
**Plan:** [202608/patch\_audit\_gate\_repair.md](https://github.com/sase-org/sase--plans/blob/main/202608/patch_audit_gate_repair.md)

## Previously Closed

> ↺ Closed 2026-08-09T11:28:45Z · done
>
> (none)
>
> Reopened 2026-08-09T11:31:21Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/patch_audit_gate_repair.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/patch_audit_gate_repair.md

<!-- sase:links:end -->

## Description

The Patch/stitch terminology gate passes on an ordinary checkout and in CI, the audit can report a defect anywhere under tests/ and smoke/ instead of rubber-stamping them, the test tree says Patch and stitch, and epic sase-hn.8 is closed with its plan marked done.

## Notes

[2026-08-09T11:28:45Z · sase-hn.8.6.land] Landing verified all four child phases and their full note histories: gate repair preserves tolerant routine lint and strict explicit audit behavior; the non-TUI and ACE TUI test sweeps use canonical Patch/stitch helpers and explicit retained-boundary annotations; and content-aware tests/smoke classification is now unconditional with the temporary flag removed. Reviewed epic commits 4a855032f, 684eddd2d, 7feb0b84b, and fbd1714d6 and the resulting Justfile, audit implementation, contract tests, and test tree. No child contains a PROPOSED FOLLOW-UP entry, so no follow-up task was warranted or declined. Integration audit from first epic commit 4a855032f through HEAD found only the epic's four child commits; master and origin/master are identical, so there are no later non-epic or base-branch changes to adapt, duplicate, or resolve. Independent verification passed: 12 focused audit tests; strict audit across main, sase-core, sase-github, sase-telegram, sase-nvim, and chezmoi with zero defects/stale rules/missing repos; git diff --check; just check-full including all lint, validation, non-visual tests, and flake baseline; and just test-visual with 570 passed, 1 skipped and unchanged PNG goldens.

[2026-08-09T11:31:33Z · sase-hn.8.6.land] DISCOVERED ISSUE: Post-start integration commit 1659154a7 restores legacy workspace-provider hookspec argument names correctly, but its new contract test leaves eight changespec_file/changespec_parent occurrences unclassified by the content-aware Patch/stitch audit. The compatibility boundary is intentional and already documented globally; add audit-visible local legacy-boundary annotations without weakening classifier rules, then rerun focused/full verification and repeat the landing close sequence.

[2026-08-09T11:31:43Z · sase-hn.8.6.land] DISCOVERED ISSUE: Post-start integration commit 1659154a7 restores legacy workspace-provider hookspec argument names correctly, but its new contract test leaves eight changespec_file/changespec_parent occurrences unclassified by the content-aware Patch/stitch audit. The compatibility boundary is intentional and already documented globally; add audit-visible local legacy-boundary annotations without weakening classifier rules, then rerun focused/full verification and repeat the landing close sequence.

[2026-08-09T11:44:43Z · wa] DISCOVERED ISSUE: Independent reproduction during unrelated glossary alias-label implementation on 2026-08-09. 'just check' passed fmt, keep-sorted, Ruff, mypy, pyscripts, test-wait, and changelog gates, then failed _lint-patch-stitch-terminology with eight unclassified legacy workspace-provider hookspec tokens in tests/test_workspace_provider_hookspec.py:88,89,126,135,240,245,251,257 (changespec_file / changespec_parent). This matches the existing post-start integration note for commit 1659154a7 and belongs to this Patch/stitch audit repair; no standalone task bead created.

[2026-08-09T11:49:14Z · wb] DISCOVERED ISSUE: Independent recurrence during unrelated new_task_dup_search implementation on 2026-08-09. 'just check' passed fmt, keep-sorted, Ruff, mypy, pyscripts, test-wait, and changelog gates, then failed _lint-patch-stitch-terminology with eight unclassified legacy workspace-provider hookspec tokens in tests/test_workspace_provider_hookspec.py:88,89,126,135,240,245,251,257 (changespec_file / changespec_parent). This matches the existing post-start integration note for commit 1659154a7 and belongs to this Patch/stitch audit repair; no standalone task bead created.

[2026-08-09T11:58:02Z · sase-hn.8.6.land] Landing close after reopened hookspec audit integration. Original child commits 4a855032f, 684eddd2d, 7feb0b84b, and fbd1714d6 remain verified; child histories still show no PROPOSED FOLLOW-UP entries. The independent wa reproduction corroborated the existing DISCOVERED ISSUE, and the unrelated transient prompt-bar xprompt selector flake observed once during verification was routed as +1 evidence to duplicate task sase-cw. Late commit 466a24c38 only raised the published sase-core-rs floor and required no adaptation. Late commit 1659154a7 correctly froze the legacy Pluggy hookspec argument names but required audit-visible local annotations for eight retained changespec_file/changespec_parent occurrences. Commit 11cd8634d adds those annotations in tests/test_workspace_provider_hookspec.py without changing frozen signatures or behavior. Interleaved commit 9591b4e37 is unrelated glossary alias-label work and required no adaptation. Final verification on HEAD 11cd8634d: strict terminology audit scanned main, sase-core, sase-github, sase-telegram, sase-nvim, and chezmoi with zero defects, zero stale required rules, and no missing repos; focused pytest for tests/test_workspace_provider_hookspec.py, tests/test_patch_stitch_terminology_audit.py, tests/test_sase_core_rs_telemetry_smoke_tool.py, and tests/ace/tui/actions/test_prompt_save_xprompt.py passed 56 tests; git diff --check passed; just check-full passed after commit including formatting, lint, SASE validation, committed plans, full tests, and flake baseline. Primary checkout and plans sidecar were clean before close.

[2026-08-09T11:58:50Z · sase-hn.8.6.land] POST-CLOSE VERIFICATION: just symvision passed after close with no stale epic-symbol exemptions and no unused public/private symbol findings.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-hn.8.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-hn.8.6.land.md) | [sase-hn.8.6](sase-hn.8.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`11cd863`](https://github.com/sase-org/sase/commit/11cd8634d6be9acd2c0e1b6fa5ff8fe5779a08ed) | test: annotate legacy workspace hook arguments | [sase-hn.8.6](sase-hn.8.6.md) | 2026-08-09 07:48:10 EDT |
