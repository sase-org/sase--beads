# Bead: sase-gv — Apostrophe entry jump on every Admin Center tab

[Bead Pages](../README.md) / sase-gv

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.uo](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.uo/README.md) · **Assignee:** `sase-gv.land`
**Created:** 2026-08-07 09:51:22 EDT · **Closed:** 2026-08-07 12:48:22 EDT
**Plan:** [202608/admin\_center\_apostrophe\_jump.md](https://github.com/sase-org/sase--plans/blob/main/202608/admin_center_apostrophe_jump.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/admin_center_apostrophe_jump.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/admin_center_apostrophe_jump.md

<!-- sase:links:end -->

## Description

Pressing the apostrophe key inside any SASE Admin Center working tab enters adaptive hint-jump mode and moves that tab's selection, using one shared implementation with the Logs tab's existing back-stack semantics.

## Notes

[2026-08-07T16:50:34Z · sase-gv.land] LAND VERIFICATION (sase-gv.land, 2026-08-07, master 8692478c9). The commit trailer on 8692478c9 closed this bead first; this note is the landing record.

VERIFIED IN SOURCE, not from phase reports. src/sase/ace/tui/modals/pane_entry_jump.py exists and owns the whole contract (hint allocation via build_jump_hint_maps, the pending-prefix matcher, a back stack capped at JUMP_BACK_STACK_LIMIT=10, both rule-5 invalidation branches, the zero-target no-op) behind four host hooks. Diffed b27059f51's LogsPane migration line by line: every named attribute and helper is gone and the four hooks reproduce the old behavior exactly (_rebuild_options() defaults selected_index to _highlighted_index(), so _jump_repaint matches the old _exit_log_jump_mode; _highlighted_index() returns int, so the mixin's added 'is not None' guard changes nothing). All seven working tabs bind the key: Config, Logs, Projects (+ both inventory sub-tabs), Statistics (keymap-driven, deliberately no mixin), Tasks, Updates (+ PluginsBrowserJumpMixin), XPrompts. Test files for every phase are present and pass (17 mixin + 10 project + 11 statistics + 9 xprompts + 9 updates + 8 config + the logs and tasks cases). docs/ace.md documents the key globally and per tab with both design decisions, and docs/configuration.md lists it in the Updates keymap table.

FOUND AND FIXED AS EPIC WORK (8692478c9). Contract rule 2 says hints come from the 0-9a-zA-Z alphabet unchanged, and three surfaces broke that:
  - LogSourceList and TaskList stop g/G for their scrollers before the pane sees them, so hints 16 and 42 were unreachable and an invalid g/G left jump mode painted. sase-gv.5 reported the Logs half; the Tasks half was unreported. Both now defer to jump mode like PluginsBrowserList.
  - XPromptBrowserPane had no key handler of its own, so with the row list focused (reachable by click) a digit hint fell through to the Admin Center's numbered tab bindings: pressing ' then 2 switched to Logs and stranded jump mode active. Reproduced, then fixed with a pane on_key that yields to the filter input.
Each fix has a regression test confirmed to fail without it. Ruled out the same class elsewhere by reading Textual's dispatch: bindings resolve at App level after the event bubbles, so a pane's on_key always wins over its own letter bindings; only these three OptionList subclasses intercept keys, and every filter input either guards explicitly or has Input stop the key first (verified for Updates: ' stays literal filter text).

INTEGRATION. Reviewed all 23 non-epic commits since b27059f51. Only notification_modal_tags.py overlaps the ace modals tree and does not touch jump. No new Admin Center row surface landed that should adopt the mixin. The Statistics jump_to_entry keymap field survived the schema and default_config edits in 0bea6801e and 72148dcab. Fast-forwarded onto origin/master d364936e2 (which added 3867fe37c, 72a3ab92c refreshing Admin Center goldens, and three test splits) and re-verified there.

VERIFICATION. just check-full on the merged tree: every lint gate green including symvision, 26999 passed / 6 failed. just test-visual: 419 passed, 1 skipped, no golden refresh needed. The 6 failures are the pre-existing snooze-note suite, reproduced identically on a stashed clean tree and filed as sase-h0.

FOLLOW-UP DISPOSITION.
  - chezmoi sase_gate skill drift breaking 'just check' SASE validation (proposed by sase-gv.2, .3, .4, .5, .6, .7 and .8): DECLINED, already fixed. Commit 364bb6f99 (bead sase-gw) defers unresolvable skill deploy drift under --check to a warning; 'just validate' is green here.
  - test_installing_prunes_the_cache_to_the_keep_limit (sase-gv.1): DECLINED, already fixed. Bead sase-gl / commit aec67f31c gave cached_baselines a deterministic mtime tie-break 16 minutes after sase-gv.1 wrote the note.
  - test_updates_pane_sase_dev_update_shows_all_commit_groups (sase-gv.1) and test_watchdog_keeps_hitch_and_stall_state_machines_independent (sase-gv.6): duplicates of umbrella task sase-ct, recorded there as +1 evidence (now 25 reports).
  - LogsPane swallows g/G (sase-gv.5): NOT filed, fixed here as epic work along with the two instances nobody reported.
  - NEW, filed by me: sase-h0 (xsmall, ready) for the sase-core-rs 0.19.2 floor that leaves six snooze-note tests red on master, and sase-h1 (medium, ready, depends on this epic) to migrate the three remaining bespoke jump state machines in notification_modal_options.py, model_picker_modal.py, and saved_agent_group_revival_modal.py onto PaneEntryJumpMixin.
  - Also noted on active epic sase-gz: its stale --epic-symbol 'sase-gz.4(...)' entry broke 'just check' repo-wide mid-landing; commit 3867fe37c removed it before I finished, and I recorded that resolution there too.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-gv.1](sase-gv.1.md) | Shared pane entry-jump mixin and Logs migration | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gv.2](sase-gv.2.md) | Tasks tab jump | ✓ closed | small | 2026-08-07 | 1 | 1 |
| [sase-gv.3](sase-gv.3.md) | XPrompts tab jump | ✓ closed | small | 2026-08-07 | 1 | 1 |
| [sase-gv.4](sase-gv.4.md) | Projects tab jump across all three sub-tabs | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gv.5](sase-gv.5.md) | Updates tab jump for Plugins and Agent CLIs | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gv.6](sase-gv.6.md) | Config tab jump over visible tree rows | ✓ closed | medium | 2026-08-07 | 1 | 1 |
| [sase-gv.7](sase-gv.7.md) | Statistics tab jump to numbered views | ✓ closed | small | 2026-08-07 | 1 | 1 |
| [sase-gv.8](sase-gv.8.md) | Documentation and full-suite verification | ✓ closed | small | 2026-08-07 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-gv: Apostrophe entry jump on every Admin Center tab [closed]"]
    n1["sase-gv.1: Shared pane entry-jump mixin and Logs migration [closed]"]
    n2["sase-gv.2: Tasks tab jump [closed]"]
    n3["sase-gv.3: XPrompts tab jump [closed]"]
    n4["sase-gv.4: Projects tab jump across all three sub-tabs [closed]"]
    n5["sase-gv.5: Updates tab jump for Plugins and Agent CLIs [closed]"]
    n6["sase-gv.6: Config tab jump over visible tree rows [closed]"]
    n7["sase-gv.7: Statistics tab jump to numbered views [closed]"]
    n8["sase-gv.8: Documentation and full-suite verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n1 -.-> n6
    n1 -.-> n7
    n2 -.-> n8
    n3 -.-> n8
    n4 -.-> n8
    n5 -.-> n8
    n6 -.-> n8
    n7 -.-> n8
```

## Dependencies

- **Blocks:** [sase-h1](../sase-h1/README.md) ✓ · ⧖ 2026-08-07

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gv.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.1/README.md) | [sase-gv.1](sase-gv.1.md) | 1 |
| [bbugyi200.athena.sase-gv.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.2/README.md) | [sase-gv.2](sase-gv.2.md) | 1 |
| [bbugyi200.athena.sase-gv.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.3/README.md) | [sase-gv.3](sase-gv.3.md) | 1 |
| [bbugyi200.athena.sase-gv.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.4/README.md) | [sase-gv.4](sase-gv.4.md) | 1 |
| [bbugyi200.athena.sase-gv.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.5/README.md) | [sase-gv.5](sase-gv.5.md) | 1 |
| [bbugyi200.athena.sase-gv.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.6/README.md) | [sase-gv.6](sase-gv.6.md) | 1 |
| [bbugyi200.athena.sase-gv.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.7/README.md) | [sase-gv.7](sase-gv.7.md) | 1 |
| [bbugyi200.athena.sase-gv.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.8/README.md) | [sase-gv.8](sase-gv.8.md) | 1 |
| [bbugyi200.athena.sase-gv.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gv.land/README.md) | [sase-gv](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b27059f`](https://github.com/sase-org/sase/commit/b27059f51d335bb101422dae2c8274a537edab15) | refactor(ace): extract a shared pane entry-jump mixin and migrate LogsPane | [sase-gv.1](sase-gv.1.md) | 2026-08-07 10:19:57 EDT |
| sase | [`9417428`](https://github.com/sase-org/sase/commit/94174283402c3b63bfc1bf9203e708e8ff13db0a) | feat(ace): wire Tasks pane onto the shared entry-jump mixin | [sase-gv.2](sase-gv.2.md) | 2026-08-07 10:48:30 EDT |
| sase | [`6103496`](https://github.com/sase-org/sase/commit/6103496016a9d3abea8e156113f2dc4178159859) | feat(ace): add entry-jump mode to all three Projects tab sub-tabs | [sase-gv.4](sase-gv.4.md) | 2026-08-07 11:05:59 EDT |
| sase | [`317b83e`](https://github.com/sase-org/sase/commit/317b83e72b1d5780ac9474218af9bfea60c30f39) | feat(ace): arm numbered-view selection via apostrophe on the Statistics tab | [sase-gv.7](sase-gv.7.md) | 2026-08-07 11:11:26 EDT |
| sase | [`02758f8`](https://github.com/sase-org/sase/commit/02758f8f18f629b85f112c0277b4f7b0cb748321) | feat(ace): add hint-jump mode to the Config Center field tree | [sase-gv.6](sase-gv.6.md) | 2026-08-07 11:11:29 EDT |
| sase | [`64922e1`](https://github.com/sase-org/sase/commit/64922e12acefbe1e202e69fa1d8146b06b7bad2e) | feat(ace): wire XPrompts browser rows onto the shared entry-jump mixin | [sase-gv.3](sase-gv.3.md) | 2026-08-07 11:13:12 EDT |
| sase | [`d7f34d8`](https://github.com/sase-org/sase/commit/d7f34d84dc9dd98447b57a499ea24fa02dcc2108) | feat(ace): add entry-jump mode to the Updates tab's Plugins and Agent CLIs panes | [sase-gv.5](sase-gv.5.md) | 2026-08-07 11:23:50 EDT |
| sase | [`3b5c76d`](https://github.com/sase-org/sase/commit/3b5c76da4e879f22388e614d8e8a6361dbff32c8) | docs(ace): document the Admin Center-wide apostrophe entry-jump key | [sase-gv.8](sase-gv.8.md) | 2026-08-07 11:56:17 EDT |
| sase | [`8692478`](https://github.com/sase-org/sase/commit/8692478c94f52ba34117cca2fa75fde74bea8a87) | fix(ace): route every jump-mode key to the pane that painted the hints | [sase-gv](README.md) | 2026-08-07 12:49:19 EDT |
