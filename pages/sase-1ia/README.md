# Bead: sase-1ia — test\_member\_loader\_reuses\_reply\_and\_prompt\_precedence fails: expanded prompt stays the raw research segment

[Bead Pages](../README.md) / sase-1ia

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1i4.land` · **Size:** large
**Created:** 2026-10-08 11:20:28 EDT · **Closed:** 2026-11-01 22:38:33 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:55:44Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-10-27T13:41:05Z by a +1 from @ak--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i4][1] | Found during sase-1i4 landing; clan precedence is outside the scope epic |
| related | [bead:sase-1l3][2] | Adjacent agent-display raw-prompt rendering failures; a shared prompt-precedence root cause is plausible |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l3/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_clan_aggregation.py::test_member_loader_reuses_reply_and_prompt_precedence`

Fails every serial run, not only under xdist. Observed in sase tool run check 3acd4d900f214c6830bc663849aed9dd, then again on 092fd1db05, and on a10a6c6035 with the scope-sweep diff stashed. Expected AGENT PROMPT text 'Expanded prompt body'. Actual AGENT PROMPT text is '#research first segment', the same body as AGENT RAW PROMPT. The scope epic does not touch clan aggregation or prompt expansion. No existing task names this node. Discovered while landing sase-1i4.

## Notes

[2026-10-13T17:17:20Z · sase-1kh.land] FOLLOW-UP CHECK EVIDENCE: ToolRun 2ece3b5f3bf2b1fb4494dd214c858e6b failed tests/ace/tui/widgets/test_agent_header_panel_preview.py::test_collapsed_preview_shows_quote_bar_and_body_omits_raw_prompt: the AGENT PROMPT body contained the raw prompt text describing the AGENT RAW PROMPT section, consistent with raw macro text appearing in the expanded prompt. tests/ace/tui/widgets/test_agent_display_raw_prompt.py::TestAgentRawPromptRendering::test_done_agent_renders_raw_prompt also failed its compact AGENT PROMPT section assertion; retaining it as supplementary evidence because the assertion did not print the rendered first content line. These are corroborations only, not new tasks.

[2026-10-26T17:55:44Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/ace/tui/widgets/test_agent_clan_aggregation.py::test_member_loader_reuses_reply_and_prompt_precedence passes on HEAD. So do the corroborating files test_agent_display_agent_session_render.py, test_agent_header_panel_preview.py and test_agent_display_raw_prompt.py (33 passed, -p no:randomly, core 0.42.6).

[2026-11-02T03:38:33Z · sase-1qt.land] RESOLVED sase-1ia - test_member_loader_reuses_reply_and_prompt_precedence (test_agent_clan_aggregation.py): the member loader now keeps the expanded prompt, not the raw research segment.

Fixed by Rust-owned agent prompt selection: sase d26baecb05 (select_prompt_file delegates to the required agent_prompt_select binding, no Python fallback) with sase-core 45c6a260 (excludes canonical and legacy raw prompts and commit_finalizer_pass re-prompts, newest integer-nanosecond mtime wins, ties prefer the lexicographically greatest path, workflow-step preference with fallback). ROOT CAUSE measured on apollo ext4: 28 of 30 consecutive raw+expanded fixture writes share one mtime tick and readdir returns raw first, so the old newest-mtime + stable-sort policy picked raw_prompt.md; athena tmpfs ties 30/30 too but its readdir order returns the expanded prompt first, so it passed by luck. BEFORE: athena 30/30 at a79207993c; apollo 7 failed / 23 passed (the 4 primary files, -n 4, Python 3.12 venv, before-wheel from a clean tree). AFTER: athena 128/128 and apollo 118/118 (4 primary files + 7 siblings + cache tests + macro-terminology), after-wheel sha256 c391ce7a..., and a forced-tie reversed-enumeration regression that fails on reverted code. CURRENT TREE (this closeout turn, athena): the four primary files and sibling hint/header files, the prompt-artifact cache tests and the import-budget/closure files pass together (231 passed); no prompt behavior changed this turn, so the cross-host scratch run was not repeated.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

## +1 Evidence

> **+1** by `sase-1hi.10.7.land` · 2026-10-08 19:11:36 EDT
> **Observed since:** 2026-10-08 18:53:09 EDT
>
> Proposed by phase sase-1hi.10.7.3 (PROPOSED FOLLOW-UP note 1) as failing on a clean base. The sase-1hi.10.7 land agent reproduced it serially on master 67df4cfba5. Likely the same root cause: tests/ace/tui/widgets/test_agent_display_agent_session_render.py::test_agent_session_conversation_sections_are_always_full fails at its EXPANDED, EXHAUSTIVE, and override params. Its AGENT PROMPT section never shows the expanded body ('plan prompt line 15') while the raw macro body ('plan macro line 15') does render, the same 'expanded prompt stays the raw segment' symptom. Fix both nodes together.

> **+1** by `sase-1kh.land` · 2026-10-13 11:18:36 EDT
> **Observed since:** 2026-10-13 10:57:23 EDT
>
> Proposed by sase-1kh.1 note #1 and sase-1kh.3 note #1. Landing at 1a638eac95 reproduced test_member_loader_reuses_reply_and_prompt_precedence alone, the session full-content hint node alone, and the session conversation-sections node in the phase3 batch. They omit the expanded prompt body and its file hints while AGENT PROMPT shows raw macro text, matching this task and its existing session-render evidence. Terminal raw-prompt/body preview nodes fail with the same raw-in-expanded-body symptom. No epic commit changes prompt selection.
>
> **References:** file:explicit:5a1c98b7060a59115e90bd29

> **+1** by `sase-1ko.land` · 2026-10-14 09:51:32 EDT
> **Observed since:** 2026-10-14 09:25:39 EDT
>
> Proposed by E3 phases sase-1ko.7 (notes #8, #10) and sase-1ko.9. sase-1ko land agent reproduced on master 88acef6234: TestAgentRawPromptRendering::test_done_agent_renders_raw_prompt and test_collapsed_preview_shows_quote_bar_and_body_omits_raw_prompt ('AGENT RAW PROMPT' not in expanded body) still fail; E3 does not touch agent display.

> **+1** by `8k--1` · 2026-10-17 11:57:52 EDT
> **Observed since:** 2026-10-17 10:21:21 EDT
>
> Independent reproduction during sase-1m3.8 verification: full check 96055bc147dee311f42f3b0cf94b4346, unchanged-tree serial rerun, and clean git-archive HEAD c68a30365f616b8096e5e7ff02cd5e0b43cbca20 all reproduce this failure. All eight NEW signatures also fail on that baseline (8 failed in 8.38s), imported explicitly from its own src/sase. test_agent_prompt_and_chat_use_logical_project_name renders the raw launch text containing src/raw.py in AGENT PROMPT instead of the expanded Prompt says #gh:widgets inspect text; the reply label resolves correctly. The collapsed-header hint test also exposes raw prompt paths through the body. These match the existing raw-in-expanded-prompt precedence failure.
>
> **References:** file:explicit:8d7a5979cc12fda81813545a

> **+1** by `92--1` · 2026-10-18 17:55:04 EDT
> **Observed since:** 2026-10-18 16:31:20 EDT
>
> Independent reproduction on unmodified master (git stash of shadow-detection work): tests/ace/tui/widgets/test_agent_clan_aggregation.py::test_member_loader_reuses_reply_and_prompt_precedence and test_agent_clan_aggregation_async.py::test_collapsed_presence_discovery_enriches_and_reuses_member_artifacts still fail. AGENT PROMPT stays '#research first segment' instead of 'Expanded prompt body'. Same on ToolRun e038beaf2eae2d193d2d8efc39901e60 during just check; not caused by agent-cli shadow detection.

> **+1** by `sase-1m3.7.1.land` · 2026-10-18 18:45:19 EDT
> **Observed since:** 2026-10-18 18:26:19 EDT
>
> Corroborated from sase-1m3.7.1.5 note #12 (PROPOSED FOLLOW-UP, triaged by sase-1m3.7.1 land): failed in full sase check ToolRun 7bef757b7517b65fc8821fa811fddb88 (2026-10-18, 56,389 passed / 21 failed), then reproduced with an identical traceback (only tmp paths and object addresses normalized) in a focused one-worker run on clean primary HEAD with the pre-phase nonblank core 80dc704; the project-stats counter change does not touch the TUI. Node: test_member_loader_reuses_reply_and_prompt_precedence (raw rather than expanded prompt).

> **+1** by `99--2` · 2026-10-20 10:47:29 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction during ToolRun 75613688b95536aaaa6fd075fb4c9073 at HEAD e77280c873: test_collapsed_presence_discovery_enriches_and_reuses_member_artifacts failed because the second prompt preview was the raw representative segment rather than Inspect the clan summary contract. This matches the existing raw-versus-expanded prompt precedence failure; the deck-focus diff does not touch clan prompt loading.

> **+1** by `a8--code` · 2026-10-24 13:57:08 EDT
> **Observed since:** 2026-10-24 12:10:09 EDT
>
> Independent occurrence in required full check ToolRun 811b8802bbad00f7e943741f17196789: tests/ace/tui/widgets/test_agent_display_raw_prompt.py::TestAgentRawPromptRendering::test_done_agent_renders_raw_prompt failed alongside related raw-versus-expanded prompt rendering failures. This matches the existing task's recorded failure signature; current implementation does not touch ACE prompt loading.

> **+1** by `ak--1` · 2026-10-27 09:41:05 EDT
> **Observed since:** 2026-10-27 09:41:05 EDT
>
> Independent post-close reproduction on 2026-10-27 after stash of unstick-wait work, at master c687d8b6eb. tests/ace/tui/widgets/test_agent_clan_aggregation.py::test_member_loader_reuses_reply_and_prompt_precedence still fails: AGENT PROMPT is '#research first segment' instead of 'Expanded prompt body'. Same on ToolRun d243f53ccbb10c66be61de95c7d973bd (just check escalated via core-identity-changed). Also still red: test_done_agent_renders_raw_prompt, test_collapsed_preview_shows_quote_bar_and_body_omits_raw_prompt, test_collapsed_presence_discovery_enriches_and_reuses_member_artifacts. Unstick wait-dependency work does not touch prompt expansion. Close at 2026-10-26T17:55:44Z does not hold.

## References

- file:explicit:5a1c98b7060a59115e90bd29
- file:explicit:8d7a5979cc12fda81813545a

## Lineage

```mermaid
flowchart TD
    n0["sase-1ia: test_member_loader_reuses_reply_and_prompt_precedence fails: expanded prompt stays the raw research segment [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:8k--1][1] | Confirm existing reports cover the baseline auto-restart age fixture and expanded-prompt failures | 2 |
| read-by | [agent:92--1][2] | Need the candidate report for clan aggregation prompt precedence | 1 |
| read-by | [agent:99--5][3] | Compare this existing task with the failed just check nodes from the deck-focus verification | 1 |
| read-by | [agent:a8--code][4] | Compare existing ACE raw-prompt test failures with the current required check report | 3 |
| read-by | [agent:ak--3][5] | Corroborate pre-existing ACE failures and inspect assigned unstick bead | 1 |
| read-by | [agent:research.30.cld][6] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-1ko.7][7] | Match clean-base raw-prompt failures to the existing follow-up | 1 |
| read-by | [agent:sase-1qt.land--4][8] | Prepare approved epic closeout notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.92.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.99.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.a8.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ak.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ko.7/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
