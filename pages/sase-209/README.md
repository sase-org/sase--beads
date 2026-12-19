# Bead: sase-209 — Suppress stranded-bead notifications during ,x kill-and-edit

[Bead Pages](../README.md) / sase-209

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1od](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1od.md) · **Assignee:** `sase-209.land`
**Created:** 2026-12-18 11:28:17 EST · **Closed:** 2026-12-18 22:54:01 EST
**Plan:** [202612/suppress\_stranded\_on\_kill\_and\_edit.md](https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/suppress_stranded_on_kill_and_edit.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/suppress_stranded_on_kill_and_edit.md

<!-- sase:links:end -->

## Description

Bead-linked agents killed and relaunched with ,x (and ,X) never trigger false-positive stranded-bead notifications, ACE toasts, escalation launches, or zombie .land relaunches while the user edits and submits the replacement, and genuinely abandoned or failed relaunches still surface truthfully.

## Notes

[2026-12-18T23:04:28Z · sase-209.land] Land verification (Steps 1-3):
- Verified Phase 1 (sase-209.1, sase-core 941b4303), Phase 2 (sase-209.2, sase 83cb978037), and Phase 3 (sase-209.3, sase 65fd0273c7) against plan:202612/suppress_stranded_on_kill_and_edit.md and both DECISIONS (cancel_release=immediate, include_wait_relaunch=yes). No child NO COMMIT notes were present.
- Audited all commits since sase-209 started in sase (13 commits) and sase-core (2 snippet commits); no conflicts or unintegrated stranded/zombie/relaunch paths.
- Fixed landing defects discovered during code review: (1) restored _pending_space_prefill cleanup into invalidate_prompt_session in src/sase/ace/tui/actions/agent_workflow/_types.py (accidentally split into cancel_relaunch_hold_preparations by sase-209.3); (2) retired any prior prompt bar sharing the same relaunch_operation before restoring holds in _begin_inflight_deferred_kill so mounting the restored bar cannot wipe restored editing holds; (3) removed misleading 'When enabled,' phrasing for w wait-relaunch in docs/reference/work-units/bead-lifecycles.md; (4) added missing Phase 3 TUI lifecycle tests in tests/ace/tui/test_relaunch_bead_hold_lifecycle.py.
- Resolved all 12 sase-209 --epic-symbol rows in Justfile: 10 are consumed in production TUI code and dropped; privatized internal-only RelaunchHoldRecord/_RelaunchHoldTarget in src/sase/bead/relaunch_hold.py and dropped their 2 rows.
- Follow-up triage:
  * sase-209.2 PROPOSED FOLLOW-UP (monitor settlement recovery flake test_a_supervisor_killed_while_its_followup_starts_is_settled): filed ready large flake task sase-20e after duplicate and active-epic checks via /sase_new_task.
  * sase-209.3 PROPOSED FOLLOW-UP (stale sase-204.3 Justfile epic-symbol rows): declined — already removed on master by commit 1a7b6da530.

[2026-12-18T23:43:26Z · sase-209.land--1] Recovery verification (monitor n4qg1v / ToolRun ab89e8a968a25e8eb4f148ee6bb38462):
- Fixed _begin_inflight_deferred_kill in src/sase/ace/tui/actions/agent_workflow/_kill_last_launch.py to run prepare_holds() synchronously when run_worker is unavailable (matching _entry_relaunch.py, _launch_hold_guard.py, and _launch_submission.py) instead of spawning a racing raw daemon thread. This resolves all 7 test_kill_and_edit_inflight.py and test_kill_and_edit_proc_id_rekey.py failures caused by sase-209.3.
- Verified 201 passed across tests/ace/tui/test_kill_and_edit*.py, tests/ace/tui/test_relaunch*.py, tests/test_relaunch_bead_hold.py, tests/ace/tui/test_pending_launch.py, tests/ace/tui/test_launch_proc_handle_rekey.py, tests/ace/tui/test_agent_jump_clan_members.py, and tests/ace/tui/test_agent_tab_cross_nav_entry_points.py, plus clean just fix, ruff, mypy on edited files, and just _lint-symvision.
- Pre-existing unrelated failures on HEAD 05b857bc8c (sase-208.5): 4 KNOWN mypy errors and 9 test_gate_finish_* TypeError failures (missing keyword-only tier argument on _stamp_bead_work_decisions/_reuse_stamped_bead_work_answers, corroborated independently in ToolRun 91d47ad8e0199458b326c88fbee9c538). Recorded DISCOVERED ISSUE note on active epic sase-208 via /sase_new_task.

[2026-12-19T00:53:15Z · sase-209.land--2] Timeout recovery (monitor p1yns1 / ToolRun 8fd5be942f3907d55eae706e504aa7d2):
- Root cause of 60m timeout: modifying Justfile escalated test (scoped) to the governed full suite (6225 test files / 67,545 tests), and the run was granted 5 pytest workers out of budget 10 (vs 14 in n4qg1v), exceeding the 60m budget after passing every lint, validation, and docs stage except the 4 pre-existing KNOWN mypy errors.
- Fast-forwarded main to origin/master (3916f0cf32) and sdd:plans to origin/main (12ee48054), resolving the Justfile symvision epic-symbol conflict cleanly (preserving all sase-20d.2 rows while dropping the remaining two sase-209 rows and stale comment). Upstream 71fd9ad7ac already fixed all 4 pre-existing sase-208.5 mypy errors and all 9 test_gate_finish_* failures.
- Verified locally on top of 3916f0cf32: just fix clean, mypy clean across edited and previously-failing files (8/8), just _lint-symvision clean, tools/check_epic_symbol_freshness clean, and 65/65 passed across tests/test_gate_finish_*.py, tests/ace/tui/test_relaunch_bead_hold_lifecycle.py, tests/ace/tui/test_kill_and_edit_inflight.py, and tests/ace/tui/test_kill_and_edit_proc_id_rekey.py.
- Re-staging prepared-completion verification monitor for just check with --timeout 120m to commit main (closing sase-209) and sdd:plans.

[2026-12-19T01:21:35Z · sase-1yx.8.1.land] DISCOVERED ISSUE: Independent verification while landing sase-1yx.8.1 on SASE 3916f0cf32, ToolRun dffaba1bf940386e66a9865d690908fd. The pending fixes in your notes 1–2 are still needed on that tree. An isolated git archive of HEAD reproduced test_late_prefill_dropped_after_dismissal retaining _pending_space_prefill plus nine deferred-kill failures. Run .venv/bin/python -m pytest -q tests/ace/tui/test_space_prefill.py tests/ace/tui/test_kill_and_edit_inflight.py tests/ace/tui/test_kill_and_edit_proc_id_rekey.py. Commit 65fd0273c7 moved cleanup under cancel_relaunch_hold_preparations and introduced the async KILL_PREPARING step. Observations include KILL_PREPARING vs KILL_PENDING, no dismiss on WAITING, and missing timers on durable rekey. Please retain both fixes on landing. No new task.

[2026-12-19T01:47:38Z · sase-1zz.land] DISCOVERED ISSUE: Relayed by sase-1zz.land from sase-1zz.5 note #9 and independently reproduced on clean origin/master 85f9a31599: 'just toobig' fails with 1 violation: src/sase/bead/relaunch_hold.py has 1192 lines (limit 1000), introduced by sase-209 commits 83cb978037 and 65fd0273c7. This breaks Master Gate lint on master (https://github.com/sase-org/sase/actions/runs/50425379773/job/155585771502) and blocks the sase 0.19.1 release train. Split src/sase/bead/relaunch_hold.py below the 1000-line limit before closing sase-209. No standalone task bead filed.

[2026-12-19T03:05:03Z · sase-209.land--3] Timeout recovery (monitor exw6nh / ToolRun 2eac4582d4e4bf3af370d18ec57bcf99) and toobig fix:
- Root cause of 120m timeout: all lint, validation, and docs stages passed (exit 0), but at test (scoped) start host memory pressure reduced configured_token_budget() to budget=1 (demand.jsonl: granted=1/budget=1), forcing the Justfile-escalated 6,225-file suite to run serially on 1 worker.
- Synced main to origin/master (6e096579ad) and sdd:plans to origin/main (bed25c295) with clean Justfile auto-merge (preserving sase-203.4, sase-20d.2, and dev-q.3.1.4 epic-symbol rows while dropping the two sase-209 rows).
- Resolved Note #5 (toobig violation on src/sase/bead/relaunch_hold.py at 1190 lines): split into public facade relaunch_hold.py (65 lines) plus _relaunch_hold_store.py (239), _relaunch_hold_mutations.py (633), and _relaunch_hold_reader.py (328). Verified '.venv/bin/toobig src 1000 850 700' passes with 0 violations.
- Verified Note #4 fixes retained: 141/141 passed across test_relaunch_bead_hold.py, test_relaunch_bead_hold_lifecycle.py, test_space_prefill.py, test_kill_and_edit_inflight.py, test_kill_and_edit_proc_id_rekey.py, test_stranded_collector.py, test_pending_launch.py, test_launch_proc_handle_rekey.py, and test_axe_chop_wait_checks_stranded_beads*.py; plus clean just fix, just _lint-symvision, mypy (7/7), and validate-committed-plans.
- Re-staging prepared-completion verification monitor for just check (--timeout 120m; host currently at 44 GiB available / budget=32 / worker range 4..14) to commit main (closing sase-209) and sdd:plans.

[2026-12-19T03:51:35Z · sase-209.land--4] Final verification (monitor 4e8a92wdh37x / ToolRun b7985053708d5eb7a64589b830252239): all formatting, lint, SASE validation, committed-plans, and docs stages passed (exit 0), and the Justfile-escalated full test suite passed 67,693/67,694 non-skipped tests (18 skipped). The sole failure was tests/test_cmdsub_source_provenance.py::test_disabled_region_in_source_stays_literal (assert (tmp_path / 'disabled-go-marker').exists() is False), which triage linked to pre-existing unrelated load-flake bead sase-1z9 (touched=false, possible_owners=[sase-1z9]; did not +1 per lint_and_test.md possible-owner rule). Confirmed passing on the unchanged tree: 32/32 file-wide (7.00s) and 3/3 isolated reruns. Submitting final commits for main (closing sase-209) and sdd:plans (status: done).

[2026-12-19T03:54:01Z · sase-209.land--4] Closed by explicit `sase stitch create -B close` after create_commit landed 1016dc08c4 ("fix(relaunch-hold): finalize sase-209 landing fixes, split store module, and clean epic symbols"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-209` if more work remains.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-209.1](sase-209.1.md) | Add relaunch\_in\_flight ownership to sase-core | ✓ closed | small | 2026-12-18 | 1 | 1 |
| [sase-209.2](sase-209.2.md) | Durable relaunch hold store, collectors, and cache invalidation | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-209.3](sase-209.3.md) | Wire TUI relaunch hold lifecycle and update docs | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-209: Suppress stranded-bead notifications during ,x kill-and-edit [closed]"]
    n1["sase-209.1: Add relaunch_in_flight ownership to sase-core [closed]"]
    n2["sase-209.2: Durable relaunch hold store, collectors, and cache invalidation [closed]"]
    n3["sase-209.3: Wire TUI relaunch hold lifecycle and update docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-209.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.1/README.md) | [sase-209.1](sase-209.1.md) | 1 |
| [bbugyi200.athena.sase-209.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-209.2.md) | [sase-209.2](sase-209.2.md) | 1 |
| [bbugyi200.athena.sase-209.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.3/README.md) | [sase-209.3](sase-209.3.md) | 1 |
| [bbugyi200.athena.sase-209.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-209.land.md) | [sase-209](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@941b430`](https://github.com/sase-org/sase-core/commit/941b4303bfc8be9024dc718bb85fd62d9da17192) | feat(core): add relaunch\_in\_flight ownership to stranded-work and zombie-plan evaluators | [sase-209.1](sase-209.1.md) | 2026-12-18 12:03:36 EST |
| sase | [`83cb978`](https://github.com/sase-org/sase/commit/83cb9780372e4b2ab1c01f131f3c71b7352cd003) | feat(bead): durable relaunch hold store, collectors, and cache invalidation (sase-209.2) | [sase-209.2](sase-209.2.md) | 2026-12-18 14:34:56 EST |
| sase | [`65fd027`](https://github.com/sase-org/sase/commit/65fd0273c7942fed4a6b3dd4cc6eea0fbc043564) | feat(tui): wire relaunch bead hold lifecycle | [sase-209.3](sase-209.3.md) | 2026-12-18 17:32:41 EST |
| sase | [`1016dc0`](https://github.com/sase-org/sase/commit/1016dc08c4db41fcf20c45df67af68d57c2325c5) | fix(relaunch-hold): finalize sase-209 landing fixes, split store module, and clean epic symbols | [sase-209](README.md) | 2026-12-18 22:53:18 EST |
| sase--plans | [`sase--plans@5c6d473`](https://github.com/sase-org/sase--plans/commit/5c6d4739663f68529b241e846c40fdf11ac3a27b) | docs(plans): mark sase-209 suppress\_stranded\_on\_kill\_and\_edit plan done | [sase-209](README.md) | 2026-12-18 22:54:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Check the relaunch phase evidence before recording reproducible failures | 2 |
| read-by | [agent:sase-208.7--1][2] | Check status of sase-209 for symvision error on origin/master | 1 |
| read-by | [agent:sase-208.8][3] | Need sase-209 status after leftover epic-symbols failed just check | 1 |
| read-by | [agent:sase-209.1][4] | Need epic scope and decisions for phase work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-208.7.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.8/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-209.1/README.md

<!-- sase:referenced-by:end -->
