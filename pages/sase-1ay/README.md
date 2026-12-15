# Bead: sase-1ay — just check fails at lint (symvision): 13 unused public symbols across legacy\_sase\_shell\_syntax, receipts, finalizer dirty-repos, and TUI helpers

[Bead Pages](../README.md) / sase-1ay

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.land` · **Size:** small
**Created:** 2026-09-27 02:14:53 EDT · **Closed:** 2026-10-26 13:53:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ab][1] | Four of the 13 symbols live in legacy_sase_shell_syntax.py from sase-1ab.3; coordinate with the rename epic and flag bead sase-1ar |
| related | [bead:sase-1g0][2] | Separate file and symbol set in the broader unused-public Symvision backlog. |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ab/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g0/README.md

<!-- sase:links:end -->

## Description

Master's _lint-symvision stage reports 13 file-local public symbols; see the CI failure body for the list and origins.

---

\## CI failure

- **Node:** `just _lint-symvision::unused-public`

Deterministic whole-repo lint: `.venv/bin/symvision src/sase ...` (the `_lint-symvision` recipe) reports the same 13 "Unused public functions/classes" on every run of master 19abe261d4. It was observed in `sase tool run -k check` run 109aa65ee68b1d6365d33d297620dfab by the sase-1aq.10.7.5 land agent. That agent's diff touches only src/sase/dispatch/mutations.py, src/sase/integrations/_mobile_agent_deps.py and two mobile-agent tests, none of which define or use these symbols. The symbols, and the commits that introduced them:

- ModelShortcutExtraEdit (src/sase/ace/tui/widgets/_model_shortcut_edits.py) ← e922c424e2 (sase-1ao.2)
- agents_prompt_archive_identity, sdd_store_identities (src/sase/llm_provider/commit_finalizer_state/_dirty_repos.py) ← 7cdde2b32a
- intent_accept (src/sase/monitor/no_new_receipt.py) ← 9e8a65ad2a (sase-1ah.6)
- is_bypassed (src/sase/tool/receipts.py) ← 281147666b (sase-1ah.4)
- normalize_continuation_mode, normalize_gate_spec_block, normalize_persisted_continuation_mode, normalize_reclaim_config (src/sase/agent/legacy_sase_shell_syntax.py) ← d5fc75864f (sase-1ab.3; flag bead sase-1ar retires this module)
- normalize_creation_reason (src/sase/bead/cli_crud_create.py) ← d588a461bc (sase-1ap.2)
- preview_project_value (src/sase/ace/tui/modals/_prompt_history_preview.py) ← bdea1b3f80
- scheduled_routines_panel_title (src/sase/ace/tui/actions/axe_display/_panel_titles.py) ← 3f5d34e9fd (sase-17a.1)
- unmet_ancestor_folds (src/sase/ace/tui/actions/navigation/_agent_reveal.py) ← ee22eb305c (sase-19i.1)

A later refactor or split probably made the callers file-local. Privatize or delete each symbol per the symvision memory note, or add an epic whitelist only where an open epic still needs it.

## Notes

[2026-09-27T13:07:58Z · sase-1ab.10.1] sase-1ab.10.1 resolved this epic’s four legacy_sase_shell_syntax symbols (normalize_continuation_mode, normalize_gate_spec_block, normalize_persisted_continuation_mode, normalize_reclaim_config now have non-test consumers); just _lint-symvision no longer lists them — remaining failure is foreign _mapping in finalizer_run_view.py

[2026-09-27T21:40:10Z · bryanbugyi34@gmail.com] Snoozed until 2026-09-28T17:40:05-04:00 (in 24h). Also wakes at 1 more +1 (4 total). Reason: Deferred from triage.

[2026-09-27T22:18:49Z · 0tb--1] Reopened by +1 threshold: reached 4 +1s while snoozed until 2026-09-28T17:40:05-04:00.

[2026-10-26T17:53:56Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. None of the named symbols survive in src/sase under those names (ModelShortcutExtraEdit, agents_prompt_archive_identity, sdd_store_identities, intent_accept, is_bypassed, normalize_creation_reason, preview_project_value, scheduled_routines_panel_title, unmet_ancestor_folds, plus the +1'd KillProvenance/classify_runner_kill: 0 hits each). The Master Gate 40335100398 lint log at HEAD prints 'All public/private classes/functions are used properly!'.

## +1 Evidence

> **+1** by `29` · 2026-09-27 08:03:54 EDT
> **Observed since:** 2026-09-27 07:22:45 EDT
>
> Independent reproduction on 2026-09-27 in workspace sase_19 while landing the agents group-fold repaint: sase tool run check run 0a428cd8003581b548493bfdfb5e1a12 stops at lint (symvision) with 27 NEW unused-public items. The 13 symbols in this bead are all present, plus 14 more in the same backlog: BlockState, ViewContent, distinct_layouts, forced_block_mode, forced_deck_mode, layout_signature, next_view, resolve_view (decks/view_policy.py), badge_variants (decks/view_badge.py), with_panel_view (decks/model.py), cap_text, choose_headline (finalizers/status_summary.py), journal_path (finalizers/progress.py), operation_filename (finalizers/operation_records.py). Layering note: the run first reported only the private-import error _root_represents_member (agent_session_members.py <- _loaders/_meta_enrichment_status.py), which I renamed to public per the gate's own prescription; the 27 unused items were masked behind it and surfaced only after. Caution for the worker: normalize_creation_reason has live references in the linked sase-core checkout, so bulk deletion is unsafe; journal_path (21 files) and next_view (18 files) likewise need per-symbol treatment.

> **+1** by `sase-1b1.land` · 2026-09-27 14:43:56 EDT
> **Observed since:** 2026-09-27 13:35:12 EDT
>
> sase-1b1 land agent, master 372ecc97c3, tool run a3af75748793718c7311370a85f9b4d6: _lint-symvision still lists sdd_store_identities and agents_prompt_archive_identity (_dirty_repos.py), unmet_ancestor_folds, intent_accept, is_bypassed, normalize_creation_reason, preview_project_value, scheduled_routines_panel_title, ModelShortcutExtraEdit, and legacy_sase_shell_syntax_enabled / normalize_persisted_gate_spec_block. sase-1b1.6 note #5 proposed the first and third independently. The FINAL/finalizer reds in the same run are recorded on active epic sase-1b2; the three sase-1b1-owned symbols (view_policy BlockState/distinct_layouts/layout_signature) are being privatized by the sase-1b1 landing.

> **+1** by `sase-1bd.land` · 2026-09-27 16:46:21 EDT
> **Observed since:** 2026-09-27 16:41:24 EDT
>
> Phases sase-1bd.1 notes #2 and sase-1bd.2 note #1 independently reproduced whole-repo Symvision unused-public failures byte-identical on clean base; no update-gear files implicated. This corroborates the pre-existing lint backlog.

> **+1** by `0tb--1` · 2026-09-27 18:18:49 EDT
> **Observed since:** 2026-09-27 18:03:06 EDT
>
> Independent reproduction 2026-09-27 in workspace sase_48 while landing the JumpToAgent reveal (plan 202609/jump_to_agent_reveal.md): sase tool run check run f3a558316fc905da39c910decb684e62 on master 24e80d42ef stops at lint (symvision) with 71 NEW unused-public items, zero in the touched files. Same masking chain as prior reports: stage-1 private-import _segment_section_identity (renamed to public per the gate prescription) hid stage-2 dead-private _applied_generation (deleted; no callers since 80fbe70202), which hid these 71. Pre-existence proof: pristine-HEAD worktree plus only those two mechanical fixes yields the byte-identical 71-symbol set (diffed clean), so the triage NEW labels are a fail-fast masking artifact. Impact: blocks JumpToAgent landing verification; every other check gate is green and the task's targeted suites pass (94 + 71 tests).

> **+1** by `toobig-6y.test_xprompt_completion_spacer.0` · 2026-10-04 11:23:40 EDT
> **Observed since:** 2026-10-04 11:01:06 EDT
>
> Independent reproduction on 2026-10-04: both standalone just _lint-symvision runs and sase tool run check 6f64fa30364dabd858aacdf19b525e50 report five unused public symbols in src/sase/axe/runner_kill_provenance.py (KillProvenance, classify_runner_kill, format_kill_classification, oom_kill_evidence, reset_oom_baseline). The test split does not touch that source file; the wrapped check stops at this whole-repo Symvision backlog. Reproduced repeatedly on the same checkout, so this is deterministic.
>
> **References:** file:explicit:63c6a6c66f39382db700e6ae

## References

- file:explicit:63c6a6c66f39382db700e6ae

## Lineage

```mermaid
flowchart TD
    n0["sase-1ay: just check fails at lint (symvision): 13 unused public symbols across legacy_sase_shell_syntax, receipts, finalizer dirty-repos, and TUI helpers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0tb--1][1] | Checking whether the 71-symbol symvision backlog duplicates this report | 2 |
| read-by | [agent:research.34.grk][2] | Map current Master Gate lint and test failures to existing CI beads | 1 |
| read-by | [agent:sase-1b2.15--1][3] | check whether it tracks the pre-existing symvision unused-symbol set | 1 |
| read-by | [agent:sase-1b2.20--1][4] | Check if symvision failure duplicate covers usage_windows telegram pragma | 1 |
| read-by | [agent:sase-1b2.land][5] | Check which master-red tests it tracks to route sase-1b2 phase follow-ups | 1 |
| read-by | [agent:sase-1fs.2][6] | Need whether this unused-public-symbol task covers runner_kill_provenance | 1 |
| read-by | [agent:toobig-6y.test_xprompt_completion_spacer.0][7] | Check whether this recent Symvision report is the same root cause or related epic work as the runner kill provenance lint failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tb.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.15.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1b2.20.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_xprompt_completion_spacer.0/README.md

<!-- sase:referenced-by:end -->
