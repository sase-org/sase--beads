# Bead: sase-nf — test\_enter\_returns\_while\_xprompt\_file\_read\_is\_blocked fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-nf

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n7.land/README.md) · **Assignee:** `sase-nf` · **Size:** large
**Created:** 2026-08-16 13:56:07 EDT · **Closed:** 2026-10-27 09:03:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella for 'flaky ACE TUI tests under the full parallel just test run'. Its close reason forbids +1/reopen and routes exactly this shape of report to a narrow task named for the failing node ID, which is why this bead exists in... |
| related | [bead:sase-j7][2] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. If this node's trigger turns out to be a poisoning test rather than a race in the blocked-read path, sase-j7.2's global-state leak d... |
| related | [bead:sase-mv][3] | the other node routed out of the same sase-n7 phase runs (tests/test_config.py config-cache class). Same 'red only in the full parallel lane' class but a different subsystem and a different likely root cause, so it was corroborated there... |
| related | [bead:sase-ol][4] | sibling node-specific 'passes in isolation, fails under the full parallel lane' tasks. This one differs in kind: it is a render-convergence race in a PNG snapshot's settle path rather than process-global state leaking between tests, so i... |
| related | [bead:sase-vn][5] | Same readiness-defect family: an ACE page queries a child widget by ID (#frontmatter-raw there, #stitches-timeline here) on a path that assumes mount completed, raising NoMatches. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mv/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ol/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vn/README.md

<!-- sase:links:end -->

## Description

DISCOVERED BY: bead sase-n7.3 during epic sase-n7 ('Get monitor reconciliation off the ACE startup critical path'), recorded as a PROPOSED FOLLOW-UP and routed to a task by sase-n7.land on 2026-08-16.

OBSERVATION: tests/ace/tui/test_xprompt_browser_load_keymap.py::test_enter_returns_while_xprompt_file_read_is_blocked failed during phase sase-n7.3's first 'just check', where the scoped lane escalated to the whole suite. The node passed when rerun in isolation, and the phase's second full 'just check' was green. The phase's own diff touched only src/sase/monitor/store.py (a bounded artifact-index query for monitor reconciliation) and tests/monitor/, so the failure is unrelated to the change under test. The same escalated run also failed tests/test_config.py::test_load_merged_config_invalid_yaml_skipped, which was routed separately as a +1 on sase-mv.

CLASS: green in isolation, red only when the whole suite runs in parallel -- the shape sase-ct was retired for. The node exercises the xprompt browser's Enter handler while an xprompt file read is deliberately blocked, so it is timing- and receiver-sensitive by construction, which is the usual signature of process-global state or scheduler contention leaking in from elsewhere in the suite rather than intra-file contention.

SCOPE: reproduce under the full parallel lane (narrow file-scoped 'just test-contention' is NOT sufficient evidence for this class -- see sase-mv, where file-level contention was already green while the full lane was red), identify whether the trigger is a poisoning test or a genuine race in the blocked-read path, fix the leak or make the node robust, then re-measure with the full parallel lane plus 'just selection-health' and tests/reproducible_flake_baseline.txt.

IMPACT: an unpredictable red node in 'just check' escalations and 'just check-full', so agents landing unrelated work must hand-triage before landing. Single observation so far; corroborate rather than duplicate if it recurs.

## Notes

[2026-08-16T17:57:54Z · sase-n7.land] RELATED: sase-ct — retired umbrella for 'flaky ACE TUI tests under the full parallel just test run'. Its close reason forbids +1/reopen and routes exactly this shape of report to a narrow task named for the failing node ID, which is why this bead exists instead of a corroboration.

[2026-08-16T17:59:08Z · sase-n7.land] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. If this node's trigger turns out to be a poisoning test rather than a race in the blocked-read path, sase-j7.2's global-state leak detector is the natural instrument, and sase-j7's land agent should know a node in this class was still red on master on 2026-08-16.

[2026-08-16T18:00:17Z · sase-n7.land] RELATED: sase-mv — the other node routed out of the same sase-n7 phase runs (tests/test_config.py config-cache class). Same 'red only in the full parallel lane' class but a different subsystem and a different likely root cause, so it was corroborated there rather than folded into this bead.

[2026-08-18T16:58:54Z · bryanbugyi34@gmail.com] Snoozed until 2026-08-21T12:58:53-04:00 (in 3d). Also wakes at 1 more +1 (3 total). Reason: Deferred from triage.

[2026-08-25T22:01:11Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:01:13Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-08-25T22:01:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-mv

[2026-08-28T22:31:21Z · 0fr--1] Reopened by +1 threshold: reached 3 +1s while snoozed until 2026-08-21T12:58:53-04:00.

[2026-10-27T13:03:16Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_enter_returns_while_macro_file_read_is_blocked (renamed from test_enter_returns_while_xprompt_file_read_is_blocked by c3914fb7c1) has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The only 7 store hit(s) are inside mass-failure records with 28+ failures each (last 2026-10-03T22:21Z). The flake-baseline gate does not count records with more than 5 failures, so these are not flake evidence. The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `05z--1` · 2026-08-18 09:18:43 EDT
> **Observed since:** 2026-08-18 09:17:40 EDT
>
> Corroborated during just check-full for the agent-role phase-label rename (v41vn20hgn9a, run started 2026-08-18T13:02:51Z): test failed under the full suite (33162 passed, 1 failed) with no relation in the diff (only src/sase/ace/tui/widgets/prompt_panel/_agent_display_content.py, _agent_display_parts.py, docs/ace.md, tests/ace/tui/widgets/test_agent_display_*.py, PNG goldens). Passed cleanly on immediate isolated rerun (1 passed in 2.72s), matching the bead's 'green in isolation, red only under full parallel lane' class.

> **+1** by `05z--2` · 2026-08-18 09:36:46 EDT
> **Observed since:** 2026-08-18 09:34:42 EDT
>
> Reproduced under just check-full full-parallel lane in workspace sase_13 (2026-08-18, monitor v41vn20hgn9a run); unrelated to the agent-role phase-label rename being landed.

> **+1** by `0fr--1` · 2026-08-28 18:31:21 EDT
> **Observed since:** 2026-08-28 18:00:24 EDT
>
> Independent reproduction 2026-08-28 under just test-scoped, which escalated to the full parallel lane (rules: core-identity-changed): 1 failed, 38018 passed, 13 skipped in 418.11s. Failed node tests/ace/tui/test_xprompt_browser_load_keymap.py::test_enter_returns_while_xprompt_file_read_is_blocked with textual.css.query.NoMatches: No nodes match '#frontmatter-raw' on FrontmatterPanel(id='frontmatter-panel', classes='hidden'). Isolated rerun of the same node passed (1 passed in 2.73s). The diff under test was the Agents-window completed-starvation fix (sase-core select_windowed_records completed budget + ACE startup_prefix_completion), not the xprompt browser Enter/blocked-read path.

> **+1** by `sase-um.9.5.land` · 2026-08-29 14:13:32 EDT
> **Observed since:** 2026-08-29 14:00:20 EDT
>
> Reproduced in CI (not the full parallel local lane) during epic sase-um.9.5, proposed by phase bead sase-um.9.5.4 (note #8) on 2026-08-29. Master Gate run 33244341435, shard test(7) job 99079106997 on SHA ca7692ee3: tests/ace/tui/test_xprompt_browser_load_keymap.py::test_enter_returns_while_xprompt_file_read_is_blocked raised an unhandled textual.css.query.NoMatches for '#frontmatter-raw' on the hidden FrontmatterPanel — the same node and the same selector this bead already records. New root-cause evidence for whoever works it: the NoMatches is raised from FrontmatterPanel/PromptInputBar on_mount, when load_xprompt_definition_into_home_prompt_bar mounts the bar after pop_screen while Path.read_text is still blocked, so it is a production mount race rather than only a parallel-lane scheduling artifact. Negative result worth keeping: deferring that on_mount setup through call_after_refresh makes the query empty during on_mount on the common path and fails 468 PromptInputBar tests, so the fix needs a mount-safe bind, not a deferral. The epic worked around the CI failure with a test-only wait (commit 4a8b8358f) and explicitly did not patch the production race.

## Lineage

```mermaid
flowchart TD
    n0["sase-nf: test_enter_returns_while_xprompt_file_read_is_blocked fails under the full parallel lane, passes in isolation [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-nf](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-nf/README.md) | [sase-nf](README.md) | 0 |
