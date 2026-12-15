# Bead: sase-r2 — test\_default\_pipe\_creates\_family\_member\_with\_fork\_and\_shared\_workspace fails under the full parallel lane, passes on isolated rerun

[Bead Pages](../README.md) / sase-r2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qt.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qt.land/README.md) · **Size:** large
**Created:** 2026-08-19 13:30:47 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-11-06T16:27:11Z by a +1 from @sase-1qz.6.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-oz][1] | another parallel-lane-only ACE/Textual flake proposed by the same epic (sase-qt); its description records the useful negative evidence (alone, whole-module, and test-contention lanes all green) that a whole-suite-only flake needs cross-f... |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oz/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_family_member_with_fork_and_shared_workspace`
- **Repro:** `just check` (escalated to the full parallel lane)

PROPOSED BY phase bead sase-qt.4 (epic sase-qt, "ACE Memory panel for browsing
and editing SASE memory notes"), routed here by that epic's land agent.

OBSERVED: the node failed once inside a full-suite `just check` run on
2026-08-19 (34045 passed in that run) and passed when rerun individually on the
same tree. The phase's diff was the Memory panel shell
(`src/sase/ace/tui/modals/memory_panel*.py`, `styles.tcss`, the modal export
table) and its tests -- it touches nothing in `sase pipe`, family creation,
forking, or workspace sharing, so the phase did not cause this.

NOT YET CORROBORATED: this is a single sighting from one workspace. The node is
NOT in `tests/reproducible_flake_baseline.txt`, so `tools/selection_health
--fail-on-new-flake` will treat a second sighting as a new flake and turn
`check-full` red. Whoever picks this up should first confirm it reproduces at
all before chasing a mechanism -- and per that file's header, add a baseline
entry naming this bead only after there is real repeat evidence.

RELEVANT CONTEXT: `tests/fakey/test_pipe_e2e.py` was last touched by
a64acb267 "feat(monitor)!: require start and stop status flags on monitor
start", which landed 2026-08-19, shortly before this sighting; that commit
changed monitor start's required flags and is worth ruling in or out. The test
creates a real family member with a fork and a shared workspace, so it is
sensitive to workspace-claim contention -- see sase-lb (allocator hands a
`sase_<N>` clone to a second agent while another is still RUNNING) and sase-qa
(a RUNNING claim row with an unrecognized trailing part is silently dropped).

SCOPE: determine whether the failure is a real race in the pipe/family/workspace
path or lane contention, then either fix it or record it in the flake baseline
under this bead with the evidence the header requires.

---

\## Flake report

- **Test:** `tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_family_member_with_fork_and_shared_workspace`
- **Repro:** `just check`

Failed once during a full-suite `just check` run on 2026-08-19 (34045 passed in that run) at epic sase-qt phase 4, then passed on an isolated rerun of the same tree. Fail rate 1/2 observed; parallel-lane only, not reproduced serially. Single workspace (sase-org/sase workspace running sase-qt.4), single head. Not present in tests/reproducible_flake_baseline.txt, so a second sighting will trip tools/selection_health --fail-on-new-flake.

## Notes

[2026-08-19T17:31:41Z · sase-qt.land] RELATED: sase-oz — another parallel-lane-only ACE/Textual flake proposed by the same epic (sase-qt); its description records the useful negative evidence (alone, whole-module, and test-contention lanes all green) that a whole-suite-only flake needs cross-file reproduction, not a single-file soak.

[2026-08-25T22:04:46Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-oz

## +1 Evidence

> **+1** by `sase-tt.land--2` · 2026-08-25 19:50:28 EDT
> **Observed since:** 2026-08-25 19:42:34 EDT
>
> Independent corroboration from epic sase-tt's land agent (sase-tt.land), master f56cf4333 + the sase-tt land diff. tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_family_member_with_fork_and_shared_workspace was promoted by 'just selection-health --fail-on-new-flake' as one of 8 reproducible flakes over the durable host store, on evidence from two independent workspaces: 20260819T142217Z-12df170f9f97 and 20260824T224521Z-e4534d265178 (both <=5-failure gate-eligible full runs). In the check-full full run I drove this turn (monitor hxz0b4zxzgcw, 37073 passed / 4 failed, 1h02m) the node PASSED, and it is one of the suite's slowest at 15.93s -- consistent with a load-sensitive timing race rather than a logic break. Confirms the existing report: fails under the full parallel lane, passes on isolated rerun.

> **+1** by `sase-1qz.6.1.land` · 2026-11-06 11:27:11 EST
> **Observed since:** 2026-11-06 11:04:31 EST
>
> Landing triage of PROPOSED FOLLOW-UPs from sase-1qz.6.1.1 note #2 and sase-1qz.6.1.7 note #1: the renamed node tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_agent_session_member_with_fork_and_shared_workspace failed in the full lane on 2026-11-03 ('Invalid fork parents fakey-e2e') and again in full check ToolRun 8670dce88cf1ee2f7a18c8de17c26943 on 2026-11-06, where triage classified it FLAKY (passed on rerun). Same full-lane-only symptom as this report, now repeated well after the stale-sweep close. Recorded by the sase-1qz.6.1 land agent.

> **+1** by `19p--1` · 2026-11-07 14:50:52 EST
> **Observed since:** 2026-11-07 14:48:35 EST
>
> Third full-lane sighting of the renamed node tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_agent_session_member_with_fork_and_shared_workspace, in scoped check ToolRun 4d441ab8c25555d7b67af8dd266a2c4d on 2026-11-07 (60521 passed / 2 failed, 1h32m wall, host load ~25). Same symptom: resolve step raised 'Invalid fork parents: parent 1 (fakey-e2e): No agent with chat history found for: fakey-e2e'. Triage classified it NEW (no owner linked). On the unchanged tree it then passed 3/3 isolated runs and the whole test_pipe_e2e.py file (4 passed). The tree under test (sidecar auto-connect leg plus protection labels) touches nothing in the pipe, fork, or chat-history path.

> **+1** by `sase-1tb.land` · 2026-11-17 19:45:11 EST
> **Observed since:** 2026-11-17 19:27:08 EST
>
> New sighting 2026-11-17, PROPOSED BY phase bead sase-1tb.6 note #6 (epic sase-1tb): tests/fakey/test_pipe_e2e.py default-pipe node failed in the full check run b28e0afcb255e9bf15fc3adc4fca3f1d (triage labeled it KNOWN); that phase only touched the artifact video viewer (src/sase/ace/tui/graphics/), nothing in sase pipe, family creation, forking, or workspaces.

> **+1** by `sase-1x4.11.land` · 2026-12-12 08:39:18 EST
> **Observed since:** 2026-12-12 08:11:45 EST
>
> Landing triage of the PROPOSED FOLLOW-UP from sase-1x4.11.2 note #1 (epic sase-1x4.11): tests/fakey/test_pipe_e2e.py::test_default_pipe_creates_agent_session_member_with_fork_and_shared_workspace failed in the scoped lane of check ToolRun f6e271adbc45b7cf1d695f487c408fbf on 2026-12-12 (pytest gear 4, load1 under 8), and triage classified it FLAKY. Host load was low this time, so heavy load is not required to trigger it. Recorded by the sase-1x4.11 land agent from the phase's evidence; not reproduced separately.

## Lineage

```mermaid
flowchart TD
    n0["sase-r2: test_default_pipe_creates_family_member_with_fork_and_shared_workspace fails under the full parallel lane, passes on isolated rerun [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:19p--1][1] | Candidate duplicate of the pipe e2e flake seen in check run 4d441ab8 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.19p.md

<!-- sase:referenced-by:end -->
