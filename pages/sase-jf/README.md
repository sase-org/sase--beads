# Bead: sase-jf — test\_stitches\_action\_override\_wins\_over\_legacy\_commits\_alias fails: 'minus' key now collides with the collapse\_panel\_folds default

[Bead Pages](../README.md) / sase-jf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.xq.md) · **Size:** small
**Created:** 2026-08-10 19:46:36 EDT · **Closed:** 2026-08-12 08:00:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-m5][1] | also an ACE keymap default-key collision (the 'minus' key colliding with collapse_panel_folds). Different keys and different root cause (that one surfaced through a registry-loading test; this one is silent because Textual's first-enable... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-m5/README.md

<!-- sase:links:end -->

## Description

tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias fails on current master (verified via git stash on a clean tree — identical failure, so this predates and is unrelated to my in-progress work). Reproduction: '.venv/bin/python -m pytest tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias -q'. It asserts reg.app.stitches_next == 'minus' after configuring stitches_next: minus in the keymap override, but gets 'j' instead. registry.py logs: "Duplicate key 'minus': action 'stitches_next' conflicts with ['collapse_panel_folds']; reverting to default 'j'". Root cause: commit 62a4ddeb5 'feat(ace): add `-` panel fold sweep with per-panel reverse' bound the minus key to a new default keymap action collapse_panel_folds, which the test's chosen override key (minus, for stitches_next) now collides with -- the test predates that default binding. Likely fix: either change the test's override key to one not claimed by any default action, or reconsider binding collapse_panel_folds to minus by default. Discovered while running just check for an unrelated CLI-rename plan (sase/repos/plans/202608/stitch_create_migration.md) in workspace sase_13; confirmed pre-existing and not caused by that change.

## Notes

[2026-08-11T00:07:04Z · sase-j8.land] ALREADY FIXED on master: commit 9c46891c5 (epic sase-j8 phase sase-j8.4, 2026-08-10T23:36:34Z) changed the override key in test_stitches_action_override_wins_over_legacy_commits_alias from 'minus' to 'f24', which no default action claims, so the collision with sase-j9.1's collapse_panel_folds default is gone. Verified from workspace sase_11 at HEAD 9c46891c5: '.venv/bin/python -m pytest tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias -q' passes, and the whole file passes (34 passed). This bead was filed from workspace sase_13 whose HEAD was 62a4ddeb5, one commit before the fix. Recommend closing as already-resolved (resolution done/superseded) unless triage wants the second half of the report — whether binding collapse_panel_folds to '-' by default is the right call — tracked separately.

[2026-08-12T12:00:08Z · yb] Backlog triage (2026-08-12): verified at HEAD 62951abcb. tests/test_keymaps_registry_loading.py:316 now overrides stitches_next with 'f24' instead of 'minus', so the collapse_panel_folds default no longer collides. '.venv/bin/python -m pytest tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias -q' -> 1 passed. Confirms the assessment sase-j8.land recorded on this bead.

## +1 Evidence

> **+1** by `sase-jd.1` · 2026-08-10 20:53:58 EDT
> **Observed since:** 2026-08-10 19:24:41 EDT
>
> Independent reproduction during external_ref_bead_identity verification: the governed full Python lane failed tests/test_keymaps_registry_loading.py::test_stitches_action_override_wins_over_legacy_commits_alias because the test's 'minus' override collided with the collapse_panel_folds default and reverted to 'j'. Fixed in this workspace by changing the test's canonical override to a non-conflicting key while preserving the legacy-alias precedence assertion.

## Lineage

```mermaid
flowchart TD
    n0["sase-jf: test_stitches_action_override_wins_over_legacy_commits_alias fails: 'minus' key now collides with the collapse_panel_folds default [closed]"]
```
