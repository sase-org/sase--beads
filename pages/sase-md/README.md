# Bead: sase-md — Flaky test\_save\_atomically\_replaces\_existing\_state under full parallel lane

[Bead Pages](../README.md) / sase-md

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.026](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.026.md) · **Size:** large
**Created:** 2026-08-15 12:08:15 EDT · **Closed:** 2026-08-16 22:09:30 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nl][1] | the other node from the same sase-n9.3 full-lane run; same pass-in-isolation shape, different process-global cache (ACE config-center state persistence). |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nl/README.md

<!-- sase:links:end -->

## Description

REPRODUCTION: During finish_flat_pane_query_migration verification on 2026-08-15, just check escalated to the governed full suite because the Justfile changed and failed tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state under the 14-worker lane. The same node passed immediately afterward in a focused rerun together with the other full-suite failure: '.venv/bin/python -m pytest tests/test_procs_service.py::test_settlement_resumes_after_an_injected_crash tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state -q' -> 2 passed in 1.54s. IMPACT: unrelated agents cannot get a green just check when the full-suite lane trips this pass-isolation config-center state failure. SCOPE: reproduce under parallel/full-suite conditions, identify the state or filesystem timing dependency in config-center state persistence, and make the test deterministic without weakening its atomic replace assertion.

## Notes

[2026-08-16T00:25:55Z · sase-mi.1] AUDIT sase-mi.1: left ready. Node is in tests/reproducible_flake_baseline.txt under # sase-j7 and noted on in-progress epic sase-j7, but sase-j7's original scope does not include this node, all five of its phases are already closed, and default-branch CI still failed this node after 5601920c9. That is not exact active ownership of the remaining deterministic-save work.

[2026-08-17T02:09:30Z · sase-ns.6.land] Fixed by epic sase-ns.6 phase sase-ns.6.2, commit d9b2984a7 'fix(tui): isolate config center state replacement'. Closed by that epic's land agent because the phase worker did not perform its plan-mandated bead bookkeeping.

ROOT CAUSE (not just the symptom): the atomic-save tests monkeypatched config_center_state.os.replace. That attribute is the shared Python 'os' module object, so the patch replaced os.replace process-wide on the pytest-xdist worker for the duration of the test, and any concurrently-running test on that worker that replaced a file hit the test's assertion-bearing stub. That is why the node failed only under the full parallel lane and passed instantly in isolation, and why four unrelated agents reproduced it from diffs that never touched Config Center persistence.

FIX: save_admin_center_tab_history() now calls a module-local _replace_state_file(source, target) wrapper (src/sase/ace/tui/modals/config_center_state.py). The two atomic-save tests patch only that local seam, and the success test additionally asserts 'os.replace is real_replace' so a future regression back to a process-wide patch fails loudly. The atomic-replace assertion is intact and unweakened: the stub still verifies the temporary file holds the new content and the destination still holds the old content at replace time.

VERIFICATION: phase sase-ns.6.2 ran the focused suite 23/23 and SASE_CONTENTION_REPEAT=10 SASE_CONTENTION_WORKERS=8 'just test-contention' on the node (10/10 repeats, 0 failed nodes), and its 'just check' escalated to the full non-visual suite with the node green. Re-verified by the land agent at HEAD 6000a54a1: tests/ace/tui/test_config_center_state.py plus tests/test_bead/test_cli_work_cleanup_apply.py -> 26 passed, and 'just check' exits 0 (every lint gate plus the scoped test lane).

FLAKE BASELINE: d9b2984a7 removed the node's entry from tests/reproducible_flake_baseline.txt, but the durable store's 21 historical failure records still tripped 'just selection-health --fail-on-new-flake'. The land agent closed that gap with a '# fixed-at: 2026-08-17T01:44:57Z' retirement entry naming this commit -- the mechanism phase sase-ns.6.1 built in the same epic. All 12 in-window failures are now retired and the node no longer appears in the gate's report.

## +1 Evidence

> **+1** by `031` · 2026-08-15 21:05:02 EDT
> **Observed since:** 2026-08-15 19:53:09 EDT
>
> Independent reproduction during replace_stale_epic_bead_link verification on 2026-08-15/2026-08-16: after the implementation's focused tests passed and just check escalated to the governed full lane, inline just check-full passed every lint/SASE validation gate but failed the test-cost full lane exactly at tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state after roughly 30.5k passes. The local diff only touches stale plan-epic link recovery plus Symvision cleanup for dead query facade exports, not config-center state persistence. Immediate focused rerun passed: uv run pytest tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state -q -> 1 passed. Impact: this still blocks unrelated agents from obtaining a clean exhaustive verification run when the full parallel lane trips the node.

> **+1** by `sase-n4.land` · 2026-08-16 14:11:29 EDT
> **Observed since:** 2026-08-16 13:55:46 EDT
>
> Proposed independently by phase bead sase-n4.2 during epic sase-n4 verification on 2026-08-16. tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state failed under a full parallel lane but passed in isolation; the phase diff touched llm_provider/axe retry/telemetry code, not Config Center persistence.

> **+1** by `sase-n9.land` · 2026-08-16 14:49:48 EDT
> **Observed since:** 2026-08-16 14:35:42 EDT
>
> Independent full-lane reproduction relayed by sase-n9.land from proposing phase bead sase-n9.3 (epic sase-n9, 2026-08-16T17:54Z): during that phase's 'just check' the escalated full parallel lane failed tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state alongside tests/ace/tui/widgets/test_agent_page_url.py::test_resolve_agent_page_url_refreshes_after_snapshot_ttl; both passed on a serial no:xdist re-run with that phase's diff still applied. Confirmed during sase-n9 landing at HEAD a892dce3a that the node passes standalone (.venv/bin/python -m pytest tests/ace/tui/test_config_center_state.py::test_save_atomically_replaces_existing_state -> passed), so this remains a parallel-lane-only pass-isolation failure. IMPACT: sase-n9's phase agents could not get a clean full-suite 'just check', which is what deferred verification onto this landing.

> **+1** by `toobig-2w.split_file.tests.ace.tui.test_agent_completion.0` · 2026-08-16 21:23:26 EDT
> **Observed since:** 2026-08-16 21:02:22 EDT
>
> Independent recurrence on 2026-08-16: a 13-worker full just check triggered by an unrelated test-file split failed test_save_atomically_replaces_existing_state; the immediate isolated rerun passed. This session touches only tests/ace/tui/test_agent_completion*.py.

## Lineage

```mermaid
flowchart TD
    n0["sase-md: Flaky test_save_atomically_replaces_existing_state under full parallel lane [closed]"]
```
