# Bead: sase-m5 — ACE Patch pane: 'o' is double-booked, so mark\_pr\_origin shadows cycle\_grouping\_mode and forward grouping-cycle is unreachable

[Bead Pages](../README.md) / sase-m5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.0j.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.0j.cld/README.md) · **Size:** medium
**Created:** 2026-08-14 15:52:50 EDT · **Closed:** 2026-08-14 17:49:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jf][1] | also an ACE keymap default-key collision (the 'minus' key colliding with collapse_panel_folds). Different keys and different root cause (that one surfaced through a registry-loading test; this one is silent because Textual's first-enable... |
| related | [bead:sase-oa][2] | closed task that first documented the Patch-pane o / grouping-cycle collision. That collision is resolved (mark_pr_origin is bang-mode !o; grouping-cycle is app-level o/O). This bead is only the leftover palette tab-scope mismatch, not a... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oa/README.md

<!-- sase:links:end -->

## Description

docs/ace.md:614 and the Patch info panel both promise that 'o'/'O' cycle the Patch grouping mode forward/reverse (BY_PROJECT -> BY_DATE -> BY_STATUS). Only 'O' works. 'o' opens the PR-origin modal instead.

ROOT CAUSE
src/sase/ace/tui/keymaps/metadata.py binds two app actions to the same default key:
  index  27: ('mark_pr_origin', 'Mark PR Origin', False)
  index 154: ('cycle_grouping_mode', 'Cycle Grouping', False)
Both default to 'o' in src/sase/default_config.yml (mark_pr_origin: "o", cycle_grouping_mode: "o") and both have priority=False. build_app_bindings() preserves _BINDING_META order, and Textual's App._check_bindings (textual 8.0.1, app.py:3905-3915) walks key_to_bindings[key] in insertion order and stops at the first binding whose run_action succeeds. mark_pr_origin is enabled on the whole Artifacts tab (_app_action_availability.py:172-174: only blocks current_tab != ARTIFACTS_TAB), so it always wins on the Patch pane and cycle_grouping_mode is never reached. The other two 'o' bindings (beads_open_bug, files_open_external) are pane-gated and correctly inert on Patches.

REPRODUCTION (executed on master e4baf0771, workspace sase_12)
  from sase.ace.tui.keymaps import load_keymap_registry
  from sase.ace.tui.keymaps.bindings import build_app_bindings
  reg = load_keymap_registry({})
  [(b.action, b.priority) for b in build_app_bindings(reg.app) if b.key == 'o']
  -> [('mark_pr_origin', False), ('beads_open_bug', False),
      ('files_open_external', False), ('cycle_grouping_mode', False)]
  [(b.action, b.priority) for b in build_app_bindings(reg.app) if b.key == 'O']
  -> [('cycle_grouping_mode_reverse', False)]

IMPACT
Forward grouping-cycle is unreachable on the Patch pane; users must press 'O' twice to advance one step. action_cycle_grouping_mode's Patch arm (actions/agents/_grouping.py:248-262) is dead code from the keyboard. src/sase/ace/tui/widgets/patch_info_panel.py:198 renders the '[group: <label>]' badge using key_display_name(app.cycle_grouping_mode), so the UI advertises a key that does not work.

SCOPE
Decide which action moves. Options: move mark_pr_origin behind the bang-mode prefix ('!o'), give it a distinct default key, or scope its availability so it only claims 'o' when it is contextually meaningful. Then update src/sase/default_config.yml, docs/ace.md (Navigation and PR Actions tables), the help modal (modals/help_modal/patches_bindings.py:71,251), and add a regression test asserting that no two app-level bindings share a default key while both being enabled on the same tab/pane.

NOTE
Found while researching the Artifacts pane contract unification (sase/repos/research/202608/unified_artifacts_pane_contract.md, section 1.3). Not caused by that work.

## Notes

[2026-08-14T19:53:06Z · research.0j.cld] RELATED: sase-jf — also an ACE keymap default-key collision (the 'minus' key colliding with collapse_panel_folds). Different keys and different root cause (that one surfaced through a registry-loading test; this one is silent because Textual's first-enabled-binding-wins dispatch hides it), but a fix here should consider whether the regression test proposed in SCOPE would also have caught sase-jf.

[2026-08-14T21:49:33Z · sase-m6.1] Fixed in sase-m6.1: mark_pr_origin default is now unbound at the app layer and lives on bang-mode !o. cycle_grouping_mode owns o on the Patch pane; docs/ace.md, help, footer, and command catalog updated. Verified by tests/test_keymaps_patch_grouping_binding.py.

[2026-08-25T22:00:29Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jf

## Lineage

```mermaid
flowchart TD
    n0["sase-m5: ACE Patch pane: 'o' is double-booked, so mark_pr_origin shadows cycle_grouping_mode and forward grouping-cycle is unreachable [closed]"]
```
