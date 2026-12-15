# Bead: sase-1mj — test\_J\_switches\_to\_the\_pulse\_and\_enter\_returns\_to\_the\_inbox stays on archive under Full CI

[Bead Pages](../README.md) / sase-1mj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lh.7.5.4.3.3.4.4.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.5.4.3.3.4.4.land.md) · **Size:** large
**Created:** 2026-10-18 08:20:43 EDT · **Closed:** 2026-10-24 22:18:46 EDT

## Previously Closed

> ↺ Closed 2026-10-19T12:39:19Z · done
>
> The phase directly repaired both issues and the recorded stress checks plus release gates passed.
>
> Reopened 2026-10-24T12:53:05Z by a +1 from @sase-1nn.8.4.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ky][1] | Same archive-column file and inbox/archive switching surface; sase-1ky is the Today-banner expand/repaint node, this bead is pulse/Enter failing to return active_view to inbox |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ky/README.md

<!-- sase:links:end -->

## Description

FAIL: Full CI 39104985574, Python 3.12 job 117611242219, SHA ae9f044bb39c22ab5702031b1507249e29a2d4da.
https://github.com/sase-org/sase/actions/runs/39104985574/job/117611242219
FAILED tests/ace/tui/test_agent_archive_column_app.py::test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox
AssertionError: assert 'archive' == 'inbox' at tests/ace/tui/test_agent_archive_column_app.py:215
(active_view stayed AGENTS_VIEW_ARCHIVE after J then Enter; expected inbox).

PASS on the unchanged tree: Full CI 39120426524 Python 3.12 at the same SHA failed only test_files_ctrl_j_scrolls_page_anchor_to_top; this archive node was absent from that failed summary. Full CI 39092843619, 39097854068, and 39112297316 completed success on the same SHA.

Fail rate in the watch window: 1 of 5 completed Full CI runs on ae9f044bb3 (the 3.12 job of 39104985574). Not reproduced serially here. Adjacent sase-1ky covers a different node in the same file (Today-banner expand/repaint), not this pulse/Enter inbox return. Closed Agents Archive epics (sase-1jm family) do not own residual CI flakes.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_column_app.py::test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox`
- **Repro:** `Full CI Python 3.12 on ae9f044bb39c22ab5702031b1507249e29a2d4da; pytest tests/ace/tui/test_agent_archive_column_app.py::test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox`

FAIL: Full CI 39104985574, Python 3.12 job 117611242219, SHA ae9f044bb39c22ab5702031b1507249e29a2d4da.
https://github.com/sase-org/sase/actions/runs/39104985574/job/117611242219
FAILED tests/ace/tui/test_agent_archive_column_app.py::test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox
AssertionError: assert 'archive' == 'inbox' at tests/ace/tui/test_agent_archive_column_app.py:215
(active_view stayed AGENTS_VIEW_ARCHIVE after J then Enter; expected inbox).

PASS on the unchanged tree: Full CI 39120426524 Python 3.12 at the same SHA failed only test_files_ctrl_j_scrolls_page_anchor_to_top; this archive node was absent from that failed summary. Full CI 39092843619, 39097854068, and 39112297316 completed success on the same SHA.

Fail rate in the watch window: 1 of 5 completed Full CI runs on ae9f044bb3 (the 3.12 job of 39104985574). Not reproduced serially here. Adjacent sase-1ky covers a different node in the same file (Today-banner expand/repaint), not this pulse/Enter inbox return. Closed Agents Archive epics (sase-1jm family) do not own residual CI flakes.

## Notes

[2026-10-19T12:39:19Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.4 with 20-run stress evidence and 74 targeted tests; release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

[2026-10-24T12:58:53Z · sase-1nn.8.4.land] Clarification of this lander's +1: 551a0f7555 added the semantic wait that is still present. The phrase timeout increase alone was not a description of that commit. The new CI timeout proves the symptom survives the existing wait; its root cause remains unestablished.

[2026-10-25T02:18:46Z · sase-1nn.8.4.3.land] Resolved by e788b1718a: readiness observes installed Archive Options, and pulse Enter waits for the event-driven AcePage settle barrier (no fixed sleep). Phase sase-1nn.8.4.3.2 ran all 6 archive tests successfully. Reviewed later Full CI 40138926091 attempt 2 all Python job summaries: no archive failure. Preserve the semantic inbox assertion. Evidence file:explicit:eca15519850917b7992759fe.

## +1 Evidence

> **+1** by `sase-1nn.8.4.land` · 2026-10-24 08:53:05 EDT
> **Observed since:** 2026-10-24 08:37:52 EDT
>
> Independent post-close recurrence found by sase-1nn.8.4.land: Full CI 40085700689 Python 3.14 job 120851129774 at dc2cc11324, after the 2026-10-19 fix/close, fails only test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox: wait_for timeout, active_view='archive', focused_section='pulse', pulse_selected=True (57117 passed). Full CI 40077730487 on the same SHA passes this node; its only pytest failure is unrelated TODO highlight. Existing 551a0f7555 wait fix is still present, so timeout increase alone did not eliminate the symptom. One failure in two runs; no new serial reproduction. Retained logs attached.
>
> **References:** file:explicit:c12008cebe29a875c6afb8fe

## References

- file:explicit:c12008cebe29a875c6afb8fe

## Lineage

```mermaid
flowchart TD
    n0["sase-1mj: test_J_switches_to_the_pulse_and_enter_returns_to_the_inbox stays on archive under Full CI [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1mk.4][1] | Need the flake beads and parent epic scope for tui-pilots phase | 1 |
| read-by | [agent:sase-1nn.8.4.3.2][2] | Need prior phase routing and owners for gate-test CI failures | 3 |
| read-by | [agent:toobig-am.archive_controller_build.0][3] | Need to compare existing Archive-column flakes against the newly observed focus assertion failure | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->
