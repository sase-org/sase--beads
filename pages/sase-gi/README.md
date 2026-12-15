# Bead: sase-gi — Ordered-list auto-numbering in the prompt input widget

[Bead Pages](../README.md) / sase-gi

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.ub](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.ub/README.md) · **Assignee:** `sase-gi.land`
**Created:** 2026-08-06 15:22:31 EDT · **Closed:** 2026-08-06 19:24:05 EDT
**Plan:** [202608/prompt\_ordered\_lists.md](https://github.com/sase-org/sase--plans/blob/main/202608/prompt_ordered_lists.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/prompt_ordered_lists.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/prompt_ordered_lists.md

<!-- sase:links:end -->

## Description

The prompt input widget grows and maintains `<N>. ` ordered lists through every keymap that already serves `- ` bullets (Ctrl+J, o, O, J, Tab, Shift+Tab), renumbering the surrounding list so its numbering is always correct, and colors ordered markers like bullet dashes.

## Notes

[2026-08-06T20:52:03Z · sase-ct] DISCOVERED ISSUE: lint (symvision) currently fails 'just check'/'just check-full' for every agent in this repo (reproduced on clean master, unrelated to any other change): the Justfile's _lint-symvision recipe passes --epic-symbol entries for 'sase-gi.2(is_prompt_ordered_marker_only)', 'sase-gi.2(is_prompt_ordered_content_column)', 'sase-gi.2(prompt_ordered_row_has_item_above)', 'sase-gi.2(prompt_ordered_sibling_prefix)', 'sase-gi.4(OrderedRun)', 'sase-gi.4(RenumberResult)', and 'sase-gi.4(renumber_ordered_runs)', but sase-gi.2 and sase-gi.4 are now both CLOSED, so symvision refuses to run ('bead is closed. Remove this stale --epic-symbol entry and clean up the symbol.'). These entries need to be removed from the Justfile invocation and the referenced symbols' pragma/whitelist status cleaned up per sase/memory/symvision.md now that the phases that justified the temporary whitelist have landed. Likely belongs in sase-gi.7 (full verification) or the epic's land phase, since check-full cannot pass until this is fixed. Discovered while verifying just check for unrelated task bead sase-ct.

[2026-08-06T23:02:21Z · sase-gj.land] DISCOVERED ISSUE: the symvision lint gate is red again on master for every agent in this repo, and the fix belongs to this epic's land phase. Found by sase-gj.land at 2026-08-06T23:0xZ while running the post-close `just symvision` sweep for epic sase-gj.

Reproduction (clean tree at 0de333e5d plus an unrelated Justfile comment edit):
  $ just symvision
  Error: --epic-symbol 'sase-gi.5(strip_prompt_ordered_marker)': bead 'sase-gi.5' is closed.
         Remove this stale --epic-symbol entry and clean up the symbol.
  error: recipe `_lint-symvision` failed on line 274 with exit code 1

This is NEW, not the batch sase-ct reported on 2026-08-06T20:52:03Z — those sase-gi.2 and sase-gi.4 entries were cleaned up and only the sase-gi.5 one is left in Justfile:273. It went stale mid-session: sase-gi.5 closed at 2026-08-06T22:32:45Z, and a `just check-full` run whose symvision stage executed shortly before that timestamp passed the gate cleanly, so the regression window is exactly that close.

What the cleanup involves, measured rather than guessed. Running symvision with the entry removed:
  Unused public functions/classes.
    strip_prompt_ordered_marker in src/sase/ace/tui/widgets/_prompt_ordered_editing.py
The symbol is defined at _prompt_ordered_editing.py:154, exported in that module's __all__ at line 56, and its only consumers are tests/ace/tui/widgets/test_prompt_ordered_list_helpers.py:20,312-313. So it is genuinely unused production code and removing the whitelist line alone will not make the gate green — per sase/memory/symvision.md the symbol itself has to be made private, deleted with its test, or given a pragma.

sase-gj.land deliberately did NOT make that change: deciding whether an ordered-list helper this epic introduced is dead or merely not yet wired up is this epic's judgment, not a passing agent's, and sase-gi.7 had only just closed. sase-gi.land should handle it as part of its own epic-symbol expiry sweep. Recorded here rather than as a task bead because this epic is the credible cause and is still in progress.

For the record, epic sase-gj had no --epic-symbol entries of its own, so its own post-close expiry sweep was a no-op.

[2026-08-06T23:24:05Z · sase-gi.land] LAND VERIFICATION for epic sase-gi (sase-gi.land, 2026-08-06, combined tree at master 9e4e4ff54).

STEP 1 — VERIFY. Read the plan (plans:202608/prompt_ordered_lists.md), all seven phase beads and every phase note, and the seven epic commits (cb1007e09 core, 686bd5f51 shift, f7f479a55 highlight, af0555bd6 newline, a3108ef4f openline, ecce0c388 join, 96a53e7ab docs). Each phase's claimed work is really in the source, not just reported:
- .1 core: _prompt_list_markers.py (MarkerFamily/ListMarker, family-scoped matching, boundary detection, bounded ownership scan, owned_block_end) and _prompt_ordered_editing.py (run scanner, Prettier style detection, renumber pass with owned-block width shifting, apply-copy/renumber/diff planner emitting one TextEdit). _prompt_bullet_editing.py really was refactored onto the shared primitives — it now imports find_list_marker/is_list_boundary_line/list_marker_owner rather than carrying its own copies. .1's numbering-rule correction note (Prettier detects repeat style from the SECOND item being 1, with a first==0 special case, not from 'second equals first' as the plan text said) is implemented in _OrderedRun.repeat_style/number_at and was honored by the later phases, which call number_at / _prompt_ordered_sibling_prefix instead of reimplementing the plan text.
- .2/.3/.4/.5 wiring is present at every integration point: plan_ordered_insert_newline ahead of the hyphen branches in action_insert_newline; _normal_open_line_plan/_apply_normal_open_line_plan hooks on VimTextArea consulted from the o/O branches with PromptTextArea overriding them; plan_prompt_ordered_shift ahead of plan_prompt_bullet_shift in INSERT Tab/Shift+Tab; _normal_join_marker_dropped/_normal_join_renumber_plan plus find_ordered_predecessor for J.
- .6 highlight: _bullet_highlight.py carries the ordered-marker span with its own quick early-out; both PNG goldens exist and pass.
- .7 docs: docs/ace.md and help_modal/binding_common.py document the numbering, run, and nesting rules.
Both DISCOVERED ISSUE notes on this bead (symvision epic-symbol expiry) are resolved by the phases themselves, not left for landing: af0555bd6 dropped the stale sase-gi.2/.4 entries sase-ct reported, and ecce0c388 dropped the sase-gi.5(strip_prompt_ordered_marker) entry sase-gj.land reported. sase-gj.land's concern that strip_prompt_ordered_marker was genuinely dead production code no longer holds — ecce0c388 wired it into _prompt_text_area_actions.py:155, where the J path composes it with strip_prompt_bullet_marker. The Justfile now carries no --epic-symbol entries at all, and no sase-gi reference survives anywhere in the repo. The whitelisted symbols that were not wired up were made private instead (OrderedRun -> _OrderedRun, RenumberResult -> _RenumberResult, renumber_ordered_runs -> _renumber_ordered_runs, and the .2 predicates), which is the correct symvision.md resolution.

STEP 2 — INTEGRATE. Reviewed all 14 non-epic commits that landed on master since cb1007e09: twelve test-selection commits (cc241fae0, 368cf151a, 87961cd0e, 6cf5a94d7, f88b7403c, 3f69267d5, 2e6ba3dff, af3aa326c, ca6c1e09e, a04295008, 0de333e5d), 2ac967d78 (agents-sync deferred prompt archives), 2c11c4eb8 (sase plan show), and 9e4e4ff54 (Justfile docs). None of them touches prompt list editing, and no integration work is owed:
- Only one of the fourteen touched src/sase/ace/tui at all — 3f69267d5, which added a cursor_blink=False guard to tests/ace/tui/widgets/test_prompt_codeblock_highlight.py. Checked whether the epic's new test_prompt_ordered_highlight.py needs the same guard: it does not, because it asserts on highlight spans and never on cursor_style rendering, so the blink-timer race cannot reach it.
- Checked for duplicated or conflicting list-marker logic the epic should now own. The only other marker parsing in the tree is _bullet_highlight.py's byte-offset multiline regexes (a deliberately different shape — whole-text spans, not line-by-line scans, with the cheap early-out the plan required) and axe_description_banner._starts_bullet / prompt_panel output-variable rendering, which are display-only and outside the prompt input widget the epic scopes to. Nothing else parses '<N>. '.
- The test-selection work needs nothing from the epic: the contract manifest is generated and guarded by tests/test_contract_manifest.py, and the known-flake classifier (reproducible_flake_nodeids) is automatic with no hand-maintained node list to update.

VERIFICATION on the combined tree, from a clean just install: just check-full green end to end (fmt python/markdown, keep-sorted, ruff, mypy, pyscripts, changelog, symvision, toobig, SASE validation, committed plans, and the full test suite), and just test-visual green (411 passed, 1 skipped) including both ordered-highlight goldens. The plan's manual sase ace smoke remains unperformed — this is a non-interactive environment, as sase-gi.7 also recorded — but its scenarios are covered by the unit, PNG-snapshot, and real-prettier formatter-agreement suites.

STEP 3 — FOLLOW-UP TRIAGE. Collected four PROPOSED FOLLOW-UP entries across the phase beads; no new task bead was warranted for any of them.
- sase-gi.1's symvision epic-symbol cleanup proposal: not a task. It was explicitly epic land work and the phases completed it themselves, as verified above.
- sase-gi.1's tests/test_bead/test_cli_work_contention_regressions.py::test_concurrent_bead_mutations_wait_past_the_old_lock_timeout flake: DECLINED, already fixed. This is task sase-e2's exact scope, and sase-e2 closed done at 2026-08-06T20:00:19Z with commit 5a1980363, which replaced the 12s deadline that doubled as a wall-clock budget with a 600s deadline that can never bind plus structural coverage. sase-gi.1 recorded its note at 20:11:13Z from a check run that predated the fix. Deliberately did not +1 sase-e2: a +1 on a closed task reopens it, and reopening an already-fixed bead on a stale observation would be wrong. The node passed in this land agent's full check-full run.
- sase-gi.2 + sase-gi.4's tests/ace/tui/util/test_stall_watchdog.py::test_watchdog_keeps_hitch_and_stall_state_machines_independent flake, and sase-gi.2's tests/ace/tui/test_agent_metadata_search.py::test_inline_metadata_search_commit_repeat_q_and_passthrough flake: both are semantic duplicates of ready task sase-ct, the umbrella for the ACE-TUI full-parallel/xdist flake class (the 2026-08-05 triage consolidated sase-cg's stall-watchdog reports and sase-dg's metadata-search reports into it). Recorded one +1 on sase-ct as sase-gi.land covering both nodes, with the stall-watchdog root-c

… and 266 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-gi.1](sase-gi.1.md) | Shared list-marker model and the ordered renumber engine | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-gi.2](sase-gi.2.md) | INSERT-mode Ctrl+J for ordered items | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-gi.3](sase-gi.3.md) | NORMAL-mode o and O for ordered items | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-gi.4](sase-gi.4.md) | INSERT-mode Tab and Shift+Tab nesting for ordered items | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-gi.5](sase-gi.5.md) | NORMAL-mode J for ordered items | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-gi.6](sase-gi.6.md) | Ordered-marker highlighting | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-gi.7](sase-gi.7.md) | Documentation, help modal, and full verification | ✓ closed | small | 2026-08-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-gi: Ordered-list auto-numbering in the prompt input widget [closed]"]
    n1["sase-gi.1: Shared list-marker model and the ordered renumber engine [closed]"]
    n2["sase-gi.2: INSERT-mode Ctrl+J for ordered items [closed]"]
    n3["sase-gi.3: NORMAL-mode o and O for ordered items [closed]"]
    n4["sase-gi.4: INSERT-mode Tab and Shift+Tab nesting for ordered items [closed]"]
    n5["sase-gi.5: NORMAL-mode J for ordered items [closed]"]
    n6["sase-gi.6: Ordered-marker highlighting [closed]"]
    n7["sase-gi.7: Documentation, help modal, and full verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n7
    n3 -.-> n5
    n3 -.-> n7
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.1/README.md) | [sase-gi.1](sase-gi.1.md) | 1 |
| [bbugyi200.athena.sase-gi.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.2/README.md) | [sase-gi.2](sase-gi.2.md) | 1 |
| [bbugyi200.athena.sase-gi.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.3/README.md) | [sase-gi.3](sase-gi.3.md) | 1 |
| [bbugyi200.athena.sase-gi.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.4/README.md) | [sase-gi.4](sase-gi.4.md) | 1 |
| [bbugyi200.athena.sase-gi.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.5/README.md) | [sase-gi.5](sase-gi.5.md) | 1 |
| [bbugyi200.athena.sase-gi.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.6/README.md) | [sase-gi.6](sase-gi.6.md) | 1 |
| [bbugyi200.athena.sase-gi.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gi.7/README.md) | [sase-gi.7](sase-gi.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cb1007e`](https://github.com/sase-org/sase/commit/cb1007e0900c4be02fe4b94d966ccbec164a503d) | feat(ace-tui): add shared list-marker model and ordered renumber engine | [sase-gi.1](sase-gi.1.md) | 2026-08-06 16:13:57 EDT |
| sase | [`686bd5f`](https://github.com/sase-org/sase/commit/686bd5f5165734e719f7809fdc0f0f0b15444102) | feat(ace-tui): nest and unnest ordered prompt items with Tab and Shift+Tab | [sase-gi.4](sase-gi.4.md) | 2026-08-06 16:36:00 EDT |
| sase | [`f7f479a`](https://github.com/sase-org/sase/commit/f7f479a55ba1a6f7bfb5130e6ab8314f831b9b17) | feat(ace-tui): highlight ordered-list markers like bullet dashes | [sase-gi.6](sase-gi.6.md) | 2026-08-06 16:43:17 EDT |
| sase | [`af0555b`](https://github.com/sase-org/sase/commit/af0555bd60926526bc9087458647f9a935e30a5f) | feat(ace-tui): grow and renumber ordered lists on INSERT-mode Ctrl+J | [sase-gi.2](sase-gi.2.md) | 2026-08-06 16:45:58 EDT |
| sase | [`a3108ef`](https://github.com/sase-org/sase/commit/a3108ef4f2950f9d7fb1d481d0704471d6317d20) | feat(ace-tui): open numbered ordered siblings on NORMAL-mode o and O | [sase-gi.3](sase-gi.3.md) | 2026-08-06 17:50:10 EDT |
| sase | [`ecce0c3`](https://github.com/sase-org/sase/commit/ecce0c3888b8381dce9fb0881a2927090d05b2e0) | feat(ace-tui): drop and renumber ordered markers on NORMAL-mode J | [sase-gi.5](sase-gi.5.md) | 2026-08-06 18:33:20 EDT |
| sase | [`96a53e7`](https://github.com/sase-org/sase/commit/96a53e7ab0d06116fd9adb8a3b18565d00cac75e) | docs(ace-tui): document ordered-list numbering, run, and nesting rules | [sase-gi.7](sase-gi.7.md) | 2026-08-06 18:51:07 EDT |
