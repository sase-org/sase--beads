# Bead: sase-p2 — Repo mentions in the prompt — highlight, preview, and jump

[Bead Pages](../README.md) / sase-p2

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.059](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.059.md) · **Assignee:** `sase-p2.land`
**Created:** 2026-08-17 18:09:16 EDT · **Closed:** 2026-08-17 23:43:12 EDT
**Plan:** [202608/prompt\_repo\_mentions.md](https://github.com/sase-org/sase--plans/blob/main/202608/prompt_repo_mentions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/prompt_repo_mentions.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/prompt_repo_mentions.md

<!-- sase:links:end -->

## Description

Repo names typed into any ACE prompt input (`sase-core`, `chezmoi`, `gh:owner/repo`) are highlighted in their own color with the same underlined link affordance glossary terms already use, and `K` / `Ctrl+]` open a repo card and the repo itself.

## Notes

[2026-08-18T01:03:11Z · toobig-30.split_file.src.sase.completion.candidates.catalog.0] DISCOVERED ISSUE: phase sase-p2.2 closed at 2026-08-18T00:45:45Z with its six Justfile --epic-symbol entries still keyed to that phase bead, so `just _lint-symvision` (and therefore every agent's mandatory `just check`) now fails repo-wide while this epic is still in progress.

REPRODUCTION: `just check` on a tree whose only diff is an unrelated refactor (splitting src/sase/completion/candidates/catalog.py) passes fmt/keep-sorted/ruff/mypy/flags/pyscripts/test-waits/changelog/terminology and then fails at lint (symvision) with six identical errors: "--epic-symbol 'sase-p2.2(<symbol>)': bead 'sase-p2.2' is closed. Remove this stale --epic-symbol entry and clean up the symbol." Entries are Justfile lines 336-341: EditorRepoMentionCatalog, EditorRepoMentionCatalogResult, RepoMentionSpan, editor_repo_mention_catalog_for_project, lookup_repo_mention, scan_repo_mentions.

CONFIRMED UNRELATED TO THE REPORTING DIFF: re-running the same symvision invocation with only those six entries dropped reports exactly those six symbols in src/sase/xprompt/repo_mention_catalog.py as unused public defs and nothing else -- i.e. the whitelist is still doing real work and the symbols are simply not consumed yet.

WHY IT LANDS ON THIS EPIC: the symbols' intended consumer is phase sase-p2.3 (K opens the repo card), which is IN_PROGRESS. The exemptions are still legitimate; they are just keyed to a bead that closed early. The fix is to retarget lines 336-341 to the still-open bead that will consume them (sase-p2.3, or the epic sase-p2) rather than to delete the symbols. RELATED: task sase-o7 tracks the systemic version of this gap.

[2026-08-18T03:43:12Z · sase-p2.land--1] LANDED. Verification, integration, and follow-up disposition below.

STEP 1 - VERIFIED. All four phases (sase-p2.1 catalog fb16cfaf8, .2 highlight 6c4132221, .3 K card f54a91175, .4 Ctrl+] jump fd2d71afc) are closed and their commits are real. Read the source against plan:202608/prompt_repo_mentions.md and confirmed: repo_mention_catalog.py's public surface; the exact-identifier and path-adjacency span filters; PromptRepoMentionMixin placed immediately after PromptGlossaryMixin in the PromptTextArea bases; the _prompt_preview/_prompt_jump fallthrough wiring; JumpChoice 'config' with its c binding; JumpTarget.config_path/line/col; the tmux -c is_dir() fix; the help-modal rows; the docs/ace.md 'Repo names' subsection and both keymap-table rows; and both PNG goldens. Every child note was addressed. sase bead epic-symbols sase-p2 reports none and the Justfile carries zero sase-p2 entries, resolving the epic's own DISCOVERED ISSUE about stale sase-p2.2 entries.

STEP 2 - INTEGRATED. Reviewed all non-epic commits since fb16cfaf8. No integration code changes were needed. The two sase-p1 epic-symbol re-keys proposed by sase-p2.3/.4 were already resolved by sase-p1's own later phases (fc882a1cc removed glossary_entry_relations; only sase-p1.7(GlossaryPanel), keyed to an open bead, remains).

VERIFICATION RUN, AND THE ONE REAL DEFECT IT FOUND. sase-p2.4 had run only 'just check' (diff-scoped lane), so this landing ran the full 'just check-full' plus 'just test-visual'. That surfaced a genuine sase-p2 regression: tests/test_keymaps_display_help.py:306 still asserted the old Ctrl+] help label 'Jump to xprompt/skill/file' after fd2d71afc relabeled the row to 'Jump to xprompt/skill/file/repo'. The scoped lane never selected that file, which is exactly the miss check-full exists to catch. Fixed and committed as 9a3327a3b 'test(ace): expect the repo-aware Ctrl+] help label'; tests/test_keymaps_display_help.py now passes 37/37, and it was the only stale reference to the old string in the repo.

FULL RESULTS. Full suite (test-cost lane): 1 failed, 32811 passed, 13 skipped -- the single failure was the help-label test above, now fixed. Visual suite: 2 failed, 700 passed, 1 skipped. Both visual failures reproduce deterministically in isolation, are unrelated to this epic, and are attributed below. check-full itself aborted early at lint (symvision) on entries owned by other epics, so its remaining gates were run individually: toobig, SASE validation, and committed plans all passed; selection-health --fail-on-new-flake failed on pre-existing records. Because symvision sits at Justfile line 680, that abort is also what hid the later gates from the earlier run.

FOLLOW-UP OUTCOMES.
1. +1 on sase-og (snippet-modal flake) -- recorded earlier in this landing.
2. DISCOVERED ISSUE on epic sase-p3: plugins.required makes 'just install' hard-fail wherever a required plugin's linked checkout is absent, which was also the true root cause of sase-p2.4's misattributed doctor config.file_hooks report.
3. New task sase-p9 (ready, small) for the zsh probe flake.
4. New this session -- DISCOVERED ISSUE on epic sase-p3 (second, same plugins.required root cause): the required-plugin install breaks test_tribe_panel_display_config_png_snapshot. The test asserts the 'research' tribe renders unstyled because it is user-owned and 'tests run against bundled defaults only'; that premise is now false, since sase-research-artifacts is force-installed, declares a [sase_config] entry point, and ships the research tribe display config. Confirmed the operator's own config is not the source by re-running with XDG_CONFIG_HOME pointed at an empty directory -- it still fails identically.
5. New this session -- DISCOVERED ISSUE on epic sase-p8: commit d8a903ac9 (phase sase-p8.3) broke test_real_fakey_completed_retry_chain_png_snapshot with AttributeError: SimpleNamespace has no attribute 'timestamp' at src/sase/axe/run_agent_retry_spawn.py:324. It swapped in result.timestamp and updated the mock in tests/fakey/test_retry_pipeline_e2e.py:180, but missed the shared harness mock at tests/fakey/harness.py:380 that still returns SimpleNamespace(pid=os.getpid()). Both visual failures survived their own epics' gates because the visual suite is excluded from just test/check/check-full and only 'just test-visual' covers it.
6. New this session -- +1 (with --verified-after-close) on sase-o0 for the red selection-health --fail-on-new-flake gate. All seven blocking records predate this run and belong to nodes already fixed under sase-ot, sase-nz, and sase-o5; they are missing '# fixed-at:' retirement declarations, exactly sase-o0's pattern. Noted that the force-reuse pair postdates f77d940d6's retirement commit, so that declaration's window did not cover every record.
7. New this session -- +1 on sase-o7 (the systemic stale-epic-symbol bead, now +8) for six stale --epic-symbol entries that turned master's symvision gate red mid-landing: sase-p3.11(RequiredPluginError), sase-p3.11(fail_closed_required_plugins), and four sase-p4.3 epic_resume_launch symbols. Their phase beads closed at 03:01:08Z and 03:01:48Z, about two minutes after a green symvision run on the identical tree. Recorded as a scope extension because this is the PHASE-close variant: sase-o7's three fix candidates are all keyed to epic close and would have missed it, and the right remedy here is a re-key rather than deletion, since all six symbols are still unconsumed and their consuming phases are still open. Also recorded as DISCOVERED ISSUE notes on epics sase-p3 and sase-p4. I deliberately did not edit those Justfile lines: choosing the re-key target needs those epics' plan knowledge, and blind re-keying is what the Symvision policy warns against.
8. New this session -- HEADS-UP note on live phase sase-p4.4: flag bead sase-pa (key 'epic_resume_gate') was filed 18 minutes before this close but its definition has not landed, so 'lint (feature flags)' is red repo-wide ('rule 8: live flag bead sase-pa has no definition'). That gate passed in the 03:03Z run on this same tree. It is sase-p4.4's to land, and no proposal was declined.

No follow-up proposal was declined. Nothing in this epic's scope remains open.

[2026-08-18T03:48:45Z · sase-p8.land] DISCOVERED ISSUE (reported by the sase-p8 land agent, 2026-08-18): commit fd2d71afc ('feat(ace): jump to repo checkout with Ctrl+]', bead sase-p2.4) renamed the Ctrl+] help label but left its assertion behind, so tests/test_keymaps_display_help.py::test_help_modal_lists_prompt_pane_focus_and_reorder fails DETERMINISTICALLY on master.

EXACT FAILURE (tests/test_keymaps_display_help.py:306):
    assert ('Ctrl+]', 'Jump to xprompt/skill/file') in pairs
    AssertionError

WHY: src/sase/ace/tui/modals/help_modal/binding_common.py:37 now reads ('Ctrl+]', 'Jump to xprompt/skill/file/repo') — the '/repo' suffix that phase sase-p2.4 added when it extended the jump target to repo checkouts. The test still asserts the pre-repo label.

CONFIRMED PRE-EXISTING AND NOT MINE: reproduced with all local edits stashed on master c033ca4c4, in isolation with -p no:randomly, and also under the full 32.9k-test parallel run. It is one of only two deterministic (non-flaky) failures on master right now.

FIX IS ONE LINE: update the expected label in the test to match binding_common.py. Recording it here rather than as a task bead because this epic's own phase introduced it and the epic is still in progress.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-p2.1](sase-p2.1.md) | Repo mention catalog | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p2.2](sase-p2.2.md) | Prompt highlighting | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p2.3](sase-p2.3.md) | K opens the repo card | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p2.4](sase-p2.4.md) | Ctrl+\] opens the repo | ✓ closed | medium | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-p2: Repo mentions in the prompt — highlight, preview, and jump [closed]"]
    n1["sase-p2.1: Repo mention catalog [closed]"]
    n2["sase-p2.2: Prompt highlighting [closed]"]
    n3["sase-p2.3: K opens the repo card [closed]"]
    n4["sase-p2.4: Ctrl+] opens the repo [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-p2.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p2.1/README.md) | [sase-p2.1](sase-p2.1.md) | 1 |
| [bbugyi200.athena.sase-p2.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-p2.2.md) | [sase-p2.2](sase-p2.2.md) | 1 |
| [bbugyi200.athena.sase-p2.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p2.3.md) | [sase-p2.3](sase-p2.3.md) | 1 |
| [bbugyi200.athena.sase-p2.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p2.4.md) | [sase-p2.4](sase-p2.4.md) | 1 |
| [bbugyi200.athena.sase-p2.land](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p2.land.md) | [sase-p2](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fb16cfa`](https://github.com/sase-org/sase/commit/fb16cfaf85fdcc9a29ba9ba64c89f6344d7e3d2e) | feat(xprompt): add project-scoped repo mention catalog | [sase-p2.1](sase-p2.1.md) | 2026-08-17 18:59:46 EDT |
| sase | [`6c41322`](https://github.com/sase-org/sase/commit/6c4132221e506c72171827e40d9e52693b167d7c) | feat(ace): highlight repo names in the prompt as lavender links | [sase-p2.2](sase-p2.2.md) | 2026-08-17 20:52:32 EDT |
| sase | [`f54a911`](https://github.com/sase-org/sase/commit/f54a911753be1eed4a6576f4a14fdde7389940fe) | feat(ace): add K repo preview card for mentioned repos | [sase-p2.3](sase-p2.3.md) | 2026-08-17 22:03:01 EDT |
| sase | [`fd2d71a`](https://github.com/sase-org/sase/commit/fd2d71afc6f26db5b086dfa6063f2a98e4f4b5f1) | feat(ace): jump to repo checkout with Ctrl+\] | [sase-p2.4](sase-p2.4.md) | 2026-08-17 22:40:56 EDT |
| sase | [`9a3327a`](https://github.com/sase-org/sase/commit/9a3327a3b5053fea8c43e1feef6cd2963000d793) | test(ace): expect the repo-aware Ctrl+\] help label | [sase-p2](README.md) | 2026-08-17 23:38:48 EDT |
