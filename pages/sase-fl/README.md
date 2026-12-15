# Bead: sase-fl — Host-owned epic launches stop failing their planner agent

[Bead Pages](../README.md) / sase-fl

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tl](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tl/README.md) · **Assignee:** `sase-fl.land`
**Created:** 2026-08-05 18:31:20 EDT · **Closed:** 2026-08-05 19:34:50 EDT
**Plan:** [202608/epic\_launch\_false\_failure.md](https://github.com/sase-org/sase--plans/blob/main/202608/epic_launch_false_failure.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/epic_launch_false_failure.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/epic_launch_false_failure.md

<!-- sase:links:end -->

## Description

An approved epic whose host-owned `sase bead work` launch is still running (or already succeeded) never marks its planner agent FAILED, a planner-side SDD publication failure is reported as exactly that, and a `sase dev update` source swap under a live agent runner is prevented where it can be and named honestly where it cannot.

## Notes

[2026-08-05T23:34:50Z · sase-fl.land] LAND VERIFICATION for epic sase-fl (host-owned epic launches stop failing their planner agent).

STEP 1 (verify): Read the epic bead, plan file (plans:202608/epic_launch_false_failure.md), and all three phase beads/notes. Independently re-read the actual source (not just trusting phase notes) for each phase via three focused code-reading passes plus my own direct read of run_agent_exec_plan_accept.py:260-590:

- sase-fl.1 (attribution): confirmed _epic_launch_is_host_owned() + _record_epic_store_failure() split both SDD-store-failure sites in handle_accepted_plan on host ownership; host-owned records sdd_publication_error, logs "the host-owned epic launch continues independently", never calls _notify_epic_launch_failure, returns None so the caller falls through to "epic_approved" with store_unusable_error cleared; unowned path is byte-identical to the pre-fix code (verified against git show 75a1ffc10); send_completion_notification appends the degraded note into the same payload defer_epic_completion hands to the launch. Ran the replaced/added tests directly — pass, no xfail/skip.
- sase-fl.2 (skew_guard): confirmed src/sase/axe/source_skew.py implements preload_post_gate_modules() (best-effort, SASE_DISABLE_IMPORT_PRELOAD=1 kill switch, debug-logged elapsed ms), snapshot_source_revision() (None outside a git checkout), and code_swap_explanation() (fires only on ImportError/AttributeError chain AND a moved revision). Confirmed wiring: revision snapshot at run_agent_runner import, preload in launch_agent_run just before run_execution_loop, and both store-failure branches route through _store_failure_detail(). Ran tests/axe/test_source_skew.py directly — 10/10 pass. Independently ran preload_post_gate_modules() live: 161 modules preloaded, matching the claimed module count (timing varies by host, not a discrepancy).
- sase-fl.3 (swap_visibility): confirmed code_swap_advisory_reader_lock() in code_swap_lock.py registers a non-flock advisory holder on a distinct suffix; code_swap_readers_active()/_live_reader_holders() and the writer's blocked_by text are blocking-only; code_swap_advisory_warning() names live advisory holders; the agent runner wraps run_execution_loop() with the advisory lock at the same startup site as the skew_guard preload; the warning surfaces in both the ACE update-preview modal and sase update's dry-run/result rendering. Tests in tests/dev_update/test_code_swap_lock.py and tests/ace/tui/test_plugins_browser_pane_sase_update_dev.py cover every claimed behavior; the pre-existing blocking-reader test is unmodified and still green.

All 5+7+6 claims across the three phases CONFIRMED against live source and passing tests, no weakened assertions, no hidden skips/xfails.

STEP 2 (integrate): git log since the epic's first commit (75a1ffc10) excluding the epic's own three commits (75a1ffc10, 4895b8f32, b5c78f972) shows exactly one other commit landed during the epic's lifetime: 4330fd0d5 ("feat(bead): add roster creation-time column and regression coverage", sase-fc.7) — touches only docs/beads.md, src/sase/bead_pages/roster.py, and bead-time tests. No overlap with axe/dev_update/source_skew/code_swap_lock; no integration work needed.

STEP 3 (follow-ups): Collected every PROPOSED FOLLOW-UP note across sase-fl.1/.2/.3 (7 raw entries, 4 unique issues after dedup) and triaged each through /sase_new_task:
1. symvision flags progress_fingerprint (src/sase/llm_provider/commit_finalizer_git.py) as an unused public symbol — reproduced live at this epic's HEAD (just symvision fails identically). Semantic duplicate of existing ready task sase-fj (same root cause: module-alias attribute access invisible to symvision); added a +1 corroboration, now +3 reports.
2. tests/ace/tui/visual/test_ace_png_snapshots_artifacts_beads.py::test_artifacts_beads_populated_png_snapshot is time-dependent/flaky (confirmed live: 3 consecutive just test-visual runs = pass, fail, fail). No existing task bead. Has a credible causal link to the still-in-progress epic sase-fc (its own phase sase-fc.7 already flagged this, naming sase-fc's own commit 256da2887 as the likely cause) — recorded as a DISCOVERED ISSUE note on sase-fc instead of filing a duplicate/misattributed task.
3. tests/test_bead/test_cli_work_contention_regressions.py::test_concurrent_bead_mutations_wait_past_the_old_lock_timeout flaky under full-suite parallel load — semantic duplicate of long-tracked ready task sase-e2 (20+ prior independent reports); added a +1 corroboration, now +21 reports.
4. handle_accepted_plan's second epic SDD-commit-failure branch (~line 516/536) is unreachable for epics because its try body is entirely not-is_epic-gated (predates sase-fl, introduced 2026-07-15 by sase-64.3, unchanged by sase-fl.1's refactor of the surrounding failure-recording logic) — no duplicate, no causally-linked active epic. Filed and readied as new task sase-fn.

No epic-caused unresolved work remains; step 3's plan-and-land loop was unnecessary. Closing directly.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-fl.1](sase-fl.1.md) | Host-owned launches own their own outcome | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fl.2](sase-fl.2.md) | Agent runners survive mid-run editable source swaps | ✓ closed | medium | 2026-08-05 | 1 | 1 |
| [sase-fl.3](sase-fl.3.md) | Dev updates name the live runners they may tear | ✓ closed | small | 2026-08-05 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-fl: Host-owned epic launches stop failing their planner agent [closed]"]
    n1["sase-fl.1: Host-owned launches own their own outcome [closed]"]
    n2["sase-fl.2: Agent runners survive mid-run editable source swaps [closed]"]
    n3["sase-fl.3: Dev updates name the live runners they may tear [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-fl.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fl.1/README.md) | [sase-fl.1](sase-fl.1.md) | 1 |
| [bbugyi200.athena.sase-fl.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fl.2/README.md) | [sase-fl.2](sase-fl.2.md) | 1 |
| [bbugyi200.athena.sase-fl.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fl.3/README.md) | [sase-fl.3](sase-fl.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`75a1ffc`](https://github.com/sase-org/sase/commit/75a1ffc10692d24c8016ee6574ad901197d1752a) | fix(axe): keep host-owned epic launches alive after an SDD store failure | [sase-fl.1](sase-fl.1.md) | 2026-08-05 18:51:04 EDT |
| sase | [`4895b8f`](https://github.com/sase-org/sase/commit/4895b8f32f64878321f3c4965f39b6d00c340eaa) | fix(axe): survive mid-run editable source swaps in agent runners | [sase-fl.2](sase-fl.2.md) | 2026-08-05 18:56:45 EDT |
| sase | [`b5c78f9`](https://github.com/sase-org/sase/commit/b5c78f972a3e21f897eadf959a2343fddec8bd74) | feat(dev-update): warn when a code swap could tear a live agent runner | [sase-fl.3](sase-fl.3.md) | 2026-08-05 19:24:42 EDT |
