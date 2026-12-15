# Bead: sase-1hy — test\_hinted\_raw\_prompt\_moves\_to\_identity\_and\_keeps\_its\_markers fails: identity raw prompt yields a duplicate file hint

[Bead Pages](../README.md) / sase-1hy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1hi.land` · **Size:** large
**Created:** 2026-10-08 05:18:46 EDT · **Closed:** 2026-11-01 22:38:45 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:55:33Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-27T13:41:20Z by a +1 from @ak--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i9][1] | Adjacent raw-prompt hint failure on a different node and symptom |
| related | [bead:sase-1l3][2] | Adjacent duplicate raw-prompt file-hint failure in the same agent-display hint pipeline |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l3/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_identity_header_raw_prompt.py::test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers`

Fails deterministically, not only in the parallel lane. On master ee3a4f6787 (2026-10-08) a serial single-node run fails every time, with or without inherited SASE_* agent env vars:

    .venv/bin/python -m pytest -q tests/ace/tui/widgets/test_identity_header_raw_prompt.py::test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers

The assertion `result.file_hints == {1: <workspace>/src/example.py}` sees an extra hint `2:` for the same path, so the same file reference is hinted twice. It also fails on 3df340f909~1 and 2268f50d79~3 (both before the Plan Decisions epic), so it predates sase-1hi. The last change to the test was 6320828878 (TUI xprompt-to-macro identifier sweep). Root cause not yet identified. sase-1hi.6 first reported it as a parallel-lane flake (PROPOSED FOLLOW-UP #2); the sase-1hi land agent reclassified it after the serial repro.

## Notes

[2026-10-13T17:17:06Z · sase-1kh.land] FOLLOW-UP CHECK EVIDENCE: ToolRun 2ece3b5f3bf2b1fb4494dd214c858e6b failed tests/ace/tui/widgets/test_agent_display_hint_cache.py::test_repeat_hint_render_reuses_result_and_renderable. The raw prompt path src/raw.py occupied hint IDs 1 and 2 while the reply moved to 3, consistent with the existing duplicate raw-prompt hint report. This is supplementary evidence, not a separate task.

[2026-10-19T20:21:36Z · sase-1m3.land] SUPPLEMENTARY EVIDENCE (sase-1m3 land agent, triaging sase-1m3.9 note #2): at master 4e5b7d2eb6, tests/ace/tui/widgets/test_agent_header_panel_basic.py::test_hint_mode_keeps_collapsed_header_unchanged fails deterministically in a serial single-node run: with the identity header collapsed and the raw prompt referencing src/example.py, update_display_with_hints still assigns a file hint to <workspace>/src/example.py (the assertion that the raw-prompt path is absent from result.file_hints fails). Same raw-prompt-hinted-from-a-second-surface family as this task's duplicate hint; test_changed_reply_invalidates_hint_document_and_mappings (already named here and on sase-1l3) also still fails at that HEAD. Not caused by the Statistics epic.

[2026-10-20T14:48:30Z · 99--2] SUPPLEMENTARY EVIDENCE (agent 99--2, 2026-10-20): ToolRun 75613688b95536aaaa6fd075fb4c9073 reproduced the hint-pipeline cluster during the full check. test_repeat_hint_render_reuses_result_and_renderable assigned src/raw.py as hints 1 and 2 and moved src/reused.py to hint 3; test_changed_reply_invalidates_hint_document_and_mappings, typed artifact-ref hints, collapsed-header hints, terminal raw-prompt hints, and identity raw-prompt hints also failed. This is supplementary to existing reports; the deck-focus diff does not touch hint rendering.

[2026-10-20T23:31:43Z · 9n--3] SUPPLEMENTARY EVIDENCE from deck-focus verification on base b15cc3fb5b: required check ToolRun a5431d1e7542e044b9d3db2263afe986 labeled test_hint_mode_keeps_typed_artifact_refs_semantic and test_hint_mode_keeps_collapsed_header_unchanged NEW. Both fail again with the two changed production modules loaded from git HEAD by a digest-validated import hook (2 failed in 6.72s). Typed refs allocate extra hints 2/3; the collapsed header still leaks src/example.py into file_hints. The header test body is AST-identical to HEAD and neither test invokes split. This supplements this session’s prior +1; no new hint defect is being claimed. Full retained report: file:explicit:64a8834f1fb3cda84d4c2398.

[2026-10-26T17:55:33Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. On HEAD with sase-core-rs 0.42.6 (the pyproject pin), the named node test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers passes. The whole hint cluster from the notes also passes: test_agent_header_panel_basic.py + test_agent_display_hint_cache.py + test_agent_display_raw_prompt_hints.py + test_identity_header_raw_prompt.py, 35 passed with -p no:randomly.

[2026-11-02T03:38:45Z · sase-1qt.land] RESOLVED sase-1hy - test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers (test_identity_header_raw_prompt.py) and the hint-pipeline siblings: the identity raw prompt no longer yields a duplicate file hint.

Fixed by Rust-owned agent prompt selection: sase d26baecb05 (select_prompt_file delegates to the required agent_prompt_select binding, no Python fallback) with sase-core 45c6a260 (excludes canonical and legacy raw prompts and commit_finalizer_pass re-prompts, newest integer-nanosecond mtime wins, ties prefer the lexicographically greatest path, workflow-step preference with fallback). ROOT CAUSE measured on apollo ext4: 28 of 30 consecutive raw+expanded fixture writes share one mtime tick and readdir returns raw first, so the old newest-mtime + stable-sort policy picked raw_prompt.md; athena tmpfs ties 30/30 too but its readdir order returns the expanded prompt first, so it passed by luck. BEFORE: athena 30/30 at a79207993c; apollo 7 failed / 23 passed (the 4 primary files, -n 4, Python 3.12 venv, before-wheel from a clean tree). AFTER: athena 128/128 and apollo 118/118 (4 primary files + 7 siblings + cache tests + macro-terminology), after-wheel sha256 c391ce7a..., and a forced-tie reversed-enumeration regression that fails on reverted code. CURRENT TREE (this closeout turn, athena): the four primary files and sibling hint/header files, the prompt-artifact cache tests and the import-budget/closure files pass together (231 passed); no prompt behavior changed this turn, so the cross-host scratch run was not repeated.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

## +1 Evidence

> **+1** by `sase-1kh.land` · 2026-10-13 11:18:28 EDT
> **Observed since:** 2026-10-13 10:57:23 EDT
>
> Proposed by sase-1kh.1 note #1 and sase-1kh.3 note #1. Landing at 1a638eac95 reproduced test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers in isolation and again in the phase3 serial node batch; the same batch makes test_changed_reply_invalidates_hint_document_and_mappings and test_repeat_hint_render_reuses_result_and_renderable allocate src/raw.py twice (hints 1 and 2, reply moved to 3). The changed-reply node passes alone, so its order sensitivity is supplementary evidence, not a separately confirmed CI bug. Epic code does not change hint rendering.
>
> **References:** file:explicit:5a1c98b7060a59115e90bd29

> **+1** by `sase-1ko.land` · 2026-10-14 09:51:24 EDT
> **Observed since:** 2026-10-14 09:25:39 EDT
>
> Proposed by E3 phases sase-1ko.6 (note #1) and sase-1ko.7 (note #7). sase-1ko land agent reproduced on master 88acef6234 (pytest -n 4 tests/ace/tui/widgets): test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers and test_changed_reply_invalidates_hint_document_and_mappings still fail; E3 does not touch hint rendering.

> **+1** by `8k--1` · 2026-10-17 11:56:54 EDT
> **Observed since:** 2026-10-17 10:21:21 EDT
>
> Independent reproduction during sase-1m3.8 verification: full check 96055bc147dee311f42f3b0cf94b4346, unchanged-tree serial rerun, and a clean git-archive HEAD c68a30365f616b8096e5e7ff02cd5e0b43cbca20 source snapshot all reproduce this failure. The eight NEW signatures fail identically on the baseline (8 failed in 8.38s), imported explicitly from its own src/sase. Identity-header hints allocate the same src/example.py twice; the hint-cache case allocates src/raw.py as 1 and 2 and moves reply src/reused.py to 3. Matches the existing duplicate raw-prompt hint report.
>
> **References:** file:explicit:8d7a5979cc12fda81813545a

> **+1** by `99` · 2026-10-20 08:12:14 EDT
> **Observed since:** 2026-10-20 07:49:21 EDT
>
> Observed at HEAD e77280c873763035f3e03cd4256f06af95d52f80 during approved deck-focus verification: tests/ace/tui/widgets/test_agent_header_panel_basic.py::test_hint_mode_keeps_collapsed_header_unchanged failed twice in combined serial pytest batches because the raw-prompt src/example.py path remained in file_hints, then passed in a direct single-node rerun on the same worktree. This corroborates the existing duplicate raw-prompt hint family while showing order sensitivity; the deck-focus diff does not touch hint rendering.

> **+1** by `9n--1` · 2026-10-20 16:31:21 EDT
> **Observed since:** 2026-10-20 16:27:44 EDT
>
> Independent reproduction during approved deck_split_keeps_focus verification at HEAD b15cc3fb5b56156729f0264cdd172e4274f771dd: tests/ace/tui/widgets/test_agent_header_panel_basic.py::test_hint_mode_keeps_collapsed_header_unchanged fails because src/example.py remains in result.file_hints while the header is collapsed. Monitor sq17mbtdsf19 / ToolRun 28a568b98e3efc9ea259dbc9b262d391 passed 717 other tests; the prior focused run passed 98. The failing node reproduces alone (1 failed in 9.01s), and again with both changed production modules (widgets.decks.layout and widgets._agent_detail_deck_layout) loaded from unchanged git HEAD via a Python import hook (1 failed in 6.88s). Its test body is unchanged and invokes no split. Same raw-prompt-from-second-surface failure as note 2; no hint code was changed. Active epic sweep found no additional causally linked prompt-precedence owner.

> **+1** by `ak--1` · 2026-10-27 09:41:20 EDT
> **Observed since:** 2026-10-27 09:41:20 EDT
>
> Independent post-close reproduction on 2026-10-27 during just check ToolRun d243f53ccbb10c66be61de95c7d973bd at master c687d8b6eb. test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers still fails with a duplicate file-hint mapping. Also still red: test_repeat_hint_render_reuses_result_and_renderable, test_hint_mode_keeps_typed_artifact_refs_semantic, test_collapsed_detached_raw_prompt_skips_markers, test_hint_mode_keeps_collapsed_header_unchanged. Unstick wait-dependency work does not touch hint rendering. Close at 2026-10-26T17:55:33Z does not hold.

> **+1** by `ak--3` · 2026-10-27 11:50:32 EDT
> **Observed since:** 2026-10-27 11:44:06 EDT
>
> Independent reproduction on ToolRun 93a905d764ddac423b82ed5054280896 (just check, 2026-10-27). tests/ace/tui/widgets/test_identity_header_raw_prompt.py::test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers still fails with a duplicate file-hint mapping (extra hint 2 for src/example.py). Sibling test_collapsed_detached_raw_prompt_skips_markers still leaks that path into file_hints. Unstick wait-dependency work does not touch hint rendering. Matches this cluster; no new task.

## References

- file:explicit:5a1c98b7060a59115e90bd29
- file:explicit:8d7a5979cc12fda81813545a

## Lineage

```mermaid
flowchart TD
    n0["sase-1hy: test_hinted_raw_prompt_moves_to_identity_and_keeps_its_markers fails: identity raw prompt yields a duplicate file hint [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:8k--1][1] | Match full-suite failure signatures to existing prompt-hint, session-rendering, and project-label reports | 2 |
| read-by | [agent:92--1][2] | Need the candidate report for raw-prompt hint markers | 1 |
| read-by | [agent:99--5][3] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:9n--3][4] | Check existing ownership of baseline hint leakage failures | 1 |
| read-by | [agent:ak--3][5] | Corroborate pre-existing ACE failures and inspect assigned unstick bead | 2 |
| read-by | [agent:research.30.cld][6] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1i4.land][7] | See if the raw-prompt hint failure is already tracked | 1 |
| read-by | [agent:sase-1ko.7][8] | Match clean-base hint failures to the existing follow-up | 1 |
| read-by | [agent:sase-1qt.land--4][9] | Check epic task closeout state | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.92.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ak.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ko.7/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
