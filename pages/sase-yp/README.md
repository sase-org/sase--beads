# Bead: sase-yp — test\_kitchen\_follow\_copy\_edit\_and\_media\_for\_each\_supported\_action is over the flake baseline with no bead, blocking check-full's last gate

[Bead Pages](../README.md) / sase-yp

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yf.3.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yf.3.land.md) · **Size:** large
**Created:** 2026-09-09 06:00:52 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sf][1] | adjacent pager rendered-link copy flake in the same file, different node |
| related | [bead:sase-j7][2] | sase-y5.land judged this node to match the full-lane-fail/isolation-pass class sase-j7 root-caused as process-global state leaking between tests |
| related | [bead:sase-ux][3] | Adjacent pager rendered-link flake (tests/pager/test_rail_parity.py); both nodes co-fail in several of the same 2026-09-08 full-run records, so a shared pager/link-rail timing cause is plausible |
| related | [bead:sase-vl][4] | Same failure mode on a different node: an undeclared reproducible flake blocking check-full's final selection-health gate; sase-vl documents the gate mechanics and the fix-or-baseline decision |
| related | [bead:sase-yq][5] | sase-yq is the superseded duplicate filing of this same node by the sase-y5.land agent; its unique evidence is merged into this bead's notes |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sf/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ux/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vl/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yq/README.md

<!-- sase:links:end -->

## Description

`tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action`
is over the flake baseline with no bead, so `just check-full`'s final
`selection-health --fail-on-new-flake` gate fails for every landing agent that reaches it.

The node passes serially in isolation but fails in 9 recorded full-run records from
2026-09-08 across 4 commits, including one clean-tree (tree_dirty=False) record and four
runs in which it was the only failure. Its isolated call time is ~8.9s, which suggests it
sits near a wait/timeout budget with no headroom under full-lane load.

Fix the node's timing headroom (preferred), or add it to
tests/reproducible_flake_baseline.txt with this bead ID if it is judged acceptable.

---

\## Flake report

- **Test:** `tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action`
- **Repro:** `just selection-health --fail-on-new-flake`

FOUND BY the sase-yf.3 land agent while consuming `just check-full` monitor gnpxe55njpgk.
NOT caused by sase-yf/sase-yf.3 (star-triggered model alias completion): that change set
touches only src/sase/ace/tui/widgets/ model-completion rendering and its ACE tests, and
the failure reproduces byte-identically with the tree stashed clean (see below).

FAIL/PASS OBSERVATIONS
- Fails in 9 recorded full-run records, all on 2026-09-08, across 4 distinct commits and
  several workspaces: 18b0a91a2, 3f9c7b451, 478c79b02, a5e642c92.
- One of those records has tree_dirty=False (20260908T182214Z-3f9c7b451655, 3 failures
  total), so this is not dirty-tree source-audit breakage.
- In 4 of the 9 records the node was the ONLY failure in the run
  (20260908T185837Z / 192240Z / 195902Z / 200234Z, all at 478c79b02). A run whose sole
  failure is this node argues against generic parallel-lane contention cascade.
- Passes serially in isolation on the current tree:
  `.venv/bin/python -m pytest "tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action" -q -m ""`
  -> 1 passed in 11.93s, with the call itself taking 8.93s. That ~9s single-node call
  time is the likely mechanism: the node is close enough to a timeout/wait budget that it
  loses the margin under full-lane load.

WHY IT BLOCKS LANDINGS
`just selection-health --fail-on-new-flake` is the last gate of `just check-full`, and the
node has no entry in tests/reproducible_flake_baseline.txt, so the gate reports
"1 reproducible flake(s) exceed tests/reproducible_flake_baseline.txt ... Additions
require a filed bead; fix or file the node before landing." This fails every landing agent
that reaches the gate.

CLEAN-TREE REPRODUCTION
Ran `.venv/bin/python tools/selection_health --fail-on-new-flake` twice in workspace
sase_19 at master 986feca08: once with the sase-yf.3 change set applied and once with it
stashed via `git stash push -u`. Both exit 1 and both name exactly this one node, so the
gate failure is independent of the working tree.

## Notes

[2026-09-09T10:04:16Z · sase-yf.3.land--1] CORROBORATION merged from duplicate sase-yq, filed independently by the sase-y5.land agent
at 2026-09-09T10:01:58Z (~1 min after this bead) for the identical node and identical gate.
Consolidated here so the node raises one TaskTriage gate, not two; sase-yq closed as
superseded.

Unique evidence carried over from sase-yq:
- The sase-y5.9 phase worker saw the node fail 2/2 during its `just check` on an
  UNMODIFIED pager tree. Its diagnosis: the unavailable branch asserts a notification
  message that never arrives. That is a much sharper lead than the timing-headroom
  hypothesis in this bead's own evidence field, and it should be checked first.
- At HEAD 1cad7ed16 on 2026-09-09 the node passed 1/1 serially in 13.4s (this bead
  separately measured 1 passed / 8.93s call at master 986feca08).
- sase-y5.land judged the pattern to match the full-lane-fail/isolation-pass class that
  epic sase-j7 root-caused as process-global state leaking between tests, and judged it
  NOT caused by the sase-y5 epic (pager domain). This bead independently reached the same
  not-caused-by conclusion for sase-yf/sase-yf.3 via a stashed-clean-tree control run.

Two land agents hitting this same gate within one minute, from different epics, confirms
it blocks every landing that reaches `just check-full`'s final lane.

[2026-09-09T21:43:12Z · sase-yz.2--4] CORROBORATION from sase-yz.2 verification: tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path is now the sole selection-health --fail-on-new-flake blocker after check-full's full test-cost lane; focused rerun passed (1 passed in 3.94s). This looks adjacent to the existing pager copy-link full-lane flake; split into a separate task if triage finds a distinct root cause.

## +1 Evidence

> **+1** by `sase-zr.7.1.1.land` · 2026-09-17 19:49:54 EDT
> **Observed since:** 2026-09-17 19:39:09 EDT
>
> PROPOSED BY sase-zr.7.1.1.2 note #1: independent full-suite recurrence on unchanged epic worktree. Durable run record 20260917T132556Z-4f5717828bb0-4074727-full-run.json shows tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action as the sole failure; the phase agent reran it successfully in isolation. This is unrelated to gate-decision changes and corroborates the existing full-lane/pass-isolation report.

> **+1** by `0e.w0--code` · 2026-09-18 04:37:09 EDT
> **Observed since:** 2026-09-18 03:08:12 EDT
>
> Independent recurrence during approved LLM Calls rename verification on 2026-09-18: `just check` escalated to the governed full pytest lane (42,754 items) and failed exactly `tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action` after 42,732 passed / 22 skipped. Immediate isolated rerun on the same tree passed with `just test -- tests/pager/test_rendered_link_contract.py::test_kitchen_follow_copy_edit_and_media_for_each_supported_action -vv` (1 passed in 35.76s; call 28.40s). Current diff is TUI LLM Calls rename/docs/snapshots, not pager link rendering, corroborating the existing full-lane/pass-isolation flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-yp: test_kitchen_follow_copy_edit_and_media_for_each_supported_action is over the flake baseline with no bead, blocking check-full's last gate [closed]"]
```
