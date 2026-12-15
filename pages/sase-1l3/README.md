# Bead: sase-1l3 — ACE agent-session render tests fail: --plan turn prompt renders as '...' and prompt hints drop out of body mappings

[Bead Pages](../README.md) / sase-1l3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +8 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.land` · **Size:** large
**Created:** 2026-10-14 09:51:58 EDT · **Closed:** 2026-11-01 22:38:39 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:56:22Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-27T13:41:13Z by a +1 from @ak--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hy][1] | Adjacent duplicate raw-prompt file-hint failure in the same agent-display hint pipeline |
| related | [bead:sase-1ia][2] | Adjacent agent-display raw-prompt rendering failures; a shared prompt-precedence root cause is plausible |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ia/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_display_agent_session_render.py::test_agent_session_conversation_sections_are_always_full`

Proposed by E3 phases sase-1ko.3 (note #1), sase-1ko.5 (note #1), and sase-1ko.7 (note #10); each
reproduced on its clean base, and none of E3's commits touch the ACE agent display. The sase-1ko land
agent reran them serially (`pytest -n 0`) on master 88acef6234 and every node failed again, so they are
deterministic, not flakes:

- tests/ace/tui/widgets/test_agent_display_agent_session_render.py::test_agent_session_conversation_sections_are_always_full
  (all 5 fold-level params): `'plan prompt line 15' in ...` fails because the --plan turn's prompt is
  rendered as `...` instead of full conversation text.
- tests/ace/tui/widgets/test_agent_display_agent_session_hints.py::test_agent_session_content_hints_are_full_at_both_levels_and_use_phase_workspace
  (prompt paths missing from body hint mappings; line 168).
- tests/ace/tui/widgets/test_agent_display_agent_session_hints.py::test_session_collapsed_detached_macro_skips_markers
- tests/ace/tui/widgets/test_agent_display_raw_prompt_hints.py::TestAgentRawPromptHintMode::test_hint_mode_renders_raw_prompt_for_terminal_agent
  (AssertionError in _agent_display_metadata_helpers.py:84/102)
- tests/ace/tui/widgets/test_agent_prompt_semantic.py::test_agent_macro_and_prompt_receive_roles_replies_do_not

These look like one agent-session prompt rendering/hint regression. The neighbouring raw-prompt and
duplicate-hint failures are tracked by sase-1ia and sase-1hy; this cluster is not named by either.
Root cause not identified.

## Notes

[2026-10-26T17:56:22Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The whole cluster passes on HEAD: test_agent_display_agent_session_render.py (all fold-level params), test_agent_display_agent_session_hints.py, test_agent_display_raw_prompt_hints.py and test_agent_prompt_semantic.py give 33 passed (-p no:randomly, core 0.42.6).

[2026-11-02T03:38:39Z · sase-1qt.land] RESOLVED sase-1l3 - the ACE agent-session render and hint files (test_agent_display_agent_session_render.py at every fold level, test_agent_display_agent_session_hints.py, test_agent_display_raw_prompt_hints.py): the --plan turn prompt renders and the prompt hints stay in the body mappings.

Fixed by Rust-owned agent prompt selection: sase d26baecb05 (select_prompt_file delegates to the required agent_prompt_select binding, no Python fallback) with sase-core 45c6a260 (excludes canonical and legacy raw prompts and commit_finalizer_pass re-prompts, newest integer-nanosecond mtime wins, ties prefer the lexicographically greatest path, workflow-step preference with fallback). ROOT CAUSE measured on apollo ext4: 28 of 30 consecutive raw+expanded fixture writes share one mtime tick and readdir returns raw first, so the old newest-mtime + stable-sort policy picked raw_prompt.md; athena tmpfs ties 30/30 too but its readdir order returns the expanded prompt first, so it passed by luck. BEFORE: athena 30/30 at a79207993c; apollo 7 failed / 23 passed (the 4 primary files, -n 4, Python 3.12 venv, before-wheel from a clean tree). AFTER: athena 128/128 and apollo 118/118 (4 primary files + 7 siblings + cache tests + macro-terminology), after-wheel sha256 c391ce7a..., and a forced-tie reversed-enumeration regression that fails on reverted code. CURRENT TREE (this closeout turn, athena): the four primary files and sibling hint/header files, the prompt-artifact cache tests and the import-budget/closure files pass together (231 passed); no prompt behavior changed this turn, so the cross-host scratch run was not repeated.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

## +1 Evidence

> **+1** by `8k--1` · 2026-10-17 11:57:04 EDT
> **Observed since:** 2026-10-17 10:21:21 EDT
>
> Independent reproduction during sase-1m3.8 verification: full check 96055bc147dee311f42f3b0cf94b4346, unchanged-tree serial rerun, and a clean git-archive HEAD c68a30365f616b8096e5e7ff02cd5e0b43cbca20 source snapshot all reproduce this failure. The eight NEW signatures fail identically on the baseline (8 failed in 8.38s), imported explicitly from its own src/sase. The collapsed session conversation still omits plan prompt line 15; full session body-hint paths are missing; the terminal-agent AGENT PROMPT compactness assertion also fails. Matches the existing session-rendering cluster.
>
> **References:** file:explicit:8d7a5979cc12fda81813545a

> **+1** by `92--1` · 2026-10-18 17:55:15 EDT
> **Observed since:** 2026-10-18 16:31:20 EDT
>
> Independent reproduction on unmodified master after stashing this turn's files: test_changed_reply_invalidates_hint_document_and_mappings expects '[2] src/second-and-longer.py' in the body but chat uses [3]; test_hint_mode_keeps_typed_artifact_refs_semantic left-side hint map has extra 2/3 entries. Also red on ToolRun e038beaf2eae2d193d2d8efc39901e60. Agent-cli shadow detection does not touch ACE display.

> **+1** by `sase-1m3.7.1.land` · 2026-10-18 18:45:11 EDT
> **Observed since:** 2026-10-18 18:26:19 EDT
>
> Corroborated from sase-1m3.7.1.5 note #12 (PROPOSED FOLLOW-UP, triaged by sase-1m3.7.1 land): failed in full sase check ToolRun 7bef757b7517b65fc8821fa811fddb88 (2026-10-18, 56,389 passed / 21 failed), then reproduced with an identical traceback (only tmp paths and object addresses normalized) in a focused one-worker run on clean primary HEAD with the pre-phase nonblank core 80dc704; the project-stats counter change does not touch the TUI. Node: tests/ace/tui/widgets/test_agent_display_agent_session_hints.py::test_session_collapsed_detached_macro_skips_markers (file_hints retains the detached raw prompt).

> **+1** by `99--2` · 2026-10-20 10:47:20 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction during ToolRun 75613688b95536aaaa6fd075fb4c9073 at HEAD e77280c873: the session render conversation test failed across its four listed fold-level cases, both agent-session hint nodes failed, and terminal-agent raw-prompt hints failed. This matches the already tracked session-render and prompt-hint failure cluster; the deck-focus diff does not touch agent-session rendering.

> **+1** by `99--4` · 2026-10-20 16:42:50 EDT
> **Observed since:** 2026-10-20 16:28:02 EDT
>
> Independent reproduction in ToolRun 37526937388d05b5dbe54f6869a0452f: full-lane check failed the same agent-session render prompt, agent-session hint, prompt semantic, and terminal-agent raw-prompt nodes listed here; this deck-focus change does not touch agent-session rendering.

> **+1** by `ak--1` · 2026-10-27 09:41:13 EDT
> **Observed since:** 2026-10-27 09:41:13 EDT
>
> Independent post-close reproduction on 2026-10-27 after stash of unstick-wait work, at master c687d8b6eb. test_agent_session_conversation_sections_are_always_full fails all fold-level params: 'plan prompt line 15' is missing and the --plan turn renders as '...'. Same on ToolRun d243f53ccbb10c66be61de95c7d973bd. Also still red: test_agent_session_content_hints_are_full_at_both_levels_and_use_phase_workspace, test_session_collapsed_detached_macro_skips_markers, test_hint_mode_renders_raw_prompt_for_terminal_agent, test_agent_session_pinned_and_workflow_authored_prompt_paths. Close at 2026-10-26T17:56:22Z does not hold.

> **+1** by `ak--3` · 2026-10-27 11:50:23 EDT
> **Observed since:** 2026-10-27 11:44:06 EDT
>
> Independent reproduction on ToolRun 93a905d764ddac423b82ed5054280896 (just check, 2026-10-27, 7 failed / 2607 passed). tests/ace/tui/widgets/test_agent_display_agent_session_render.py::test_agent_session_conversation_sections_are_always_full still fails all fold-level params: 'plan prompt line 15' is missing and the --plan turn renders as '...'. Unstick wait-dependency work does not touch ACE session rendering. Matches this cluster; no new task.

> **+1** by `15p--code` · 2026-10-28 23:25:57 EDT
> **Observed since:** 2026-10-28 22:12:27 EDT
>
> Observed during approved monitor-jump work on tree 60a4fe8a927234bec6b40210215f1ea9831c76bc. Targeted PNG update run da3bd30244f045059039acbb7f0cad85 failed tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel_monitor.py::test_agent_session_panel_turns_monitor_metadata_png_snapshot identically on the initial capture and both serial recoveries: after expanding SESSION TURNS, the --plan text is absent from the SVG. The changed code only affects clan roster and tribe unit aggregation; this session-turn detail path is unaffected. The failure is deterministic across three attempts and matches the existing --plan renders as '...' session rendering defect.
>
> **References:** file:explicit:53ff8ab43ac6dfbd75a787bd

## References

- file:explicit:8d7a5979cc12fda81813545a
- file:explicit:53ff8ab43ac6dfbd75a787bd

## Lineage

```mermaid
flowchart TD
    n0["sase-1l3: ACE agent-session render tests fail: --plan turn prompt renders as '...' and prompt hints drop out of body mappings [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15p--code][1] | Check whether the repeatable Agents session monitor visual assertion is the same existing CI failure | 1 |
| read-by | [agent:8k--1][2] | Match full-suite failure signatures to existing prompt-hint, session-rendering, and project-label reports | 1 |
| read-by | [agent:92--1][3] | Need whether ACE hint-mapping failures duplicate this report | 1 |
| read-by | [agent:99--5][4] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:9n--3][5] | Check scope of baseline prompt-rendering and hint failures | 1 |
| read-by | [agent:ak--3][6] | Corroborate pre-existing ACE failures and inspect assigned unstick bead | 1 |
| read-by | [agent:research.30.cld][7] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1qt.land--4][8] | Prepare approved epic closeout notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15p.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.92.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ak.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
