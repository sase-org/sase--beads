# Bead: sase-1ra — Next-ten task beads: honest update-skew failures, reboot recovery, and the false-red test backlog

[Bead Pages](../README.md) / sase-1ra

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18d.md) · **Assignee:** `sase-1ra.land`
**Created:** 2026-11-04 17:59:12 EST
**Plan:** [202611/next\_ten\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202611/next_ten_task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/next_ten_task_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/next_ten_task_beads.md

<!-- sase:links:end -->

## Description

The ten task beads ranked by the 2026-11-04 next-ten research report are fixed, verified, and closed, together with the three beads the report attached to them (sase-1i6, sase-1jd, sase-12u). None of this work collides with the live Agent Hijack (sase-1qz), publication (sase-1r8), or v0.19.0 release (sase-1r2) epics.

## Notes

[2026-11-05T20:11:26Z · 18t] DISCOVERED ISSUE: Independent verification of the approved leader-j fallback on base 7896ea657b8ef77c72f16cb309ca70f100e05381 found a baseline test-isolation regression introduced by phase sase-1ra.5 commit 45bcf6fe398. tests/ace/tui/test_log_panel_keymap.py:331 calls monkeypatch.undo() on the shared fixture. tests/test_pytest_isolation_guards.py::test_no_undo_on_shared_monkeypatch_fixture and ::test_session_sandbox_seal_is_not_first_test both fail from this call. Clean HEAD baseline across all seven failing modules reproduced exactly these two failures (55 passed); the leader-j patch was restored byte-for-byte afterward. ToolRun 59da2c2520c53d49ce2e5f80e19d3d22 passed lint/docs but broad tests ended 60155 passed, 31 failed, 18 skipped. All 29 other failures were on worker gw6 and passed targeted reruns on the unchanged implementation tree; their shared-state cause remains unestablished. Suggested repair for the deterministic regression: scope the Path I/O blocks with monkeypatch.context() so warming keymap defaults never undoes shared isolation. Complete check output, isolated reruns, and clean-baseline evidence: file:explicit:428818171123556f8eb3996d. No separate task created because the introducing phase belongs to this active epic.

[2026-11-05T23:00:06Z · 18y] DISCOVERED ISSUE: Independent recurrence during continuation_finalizer_inheritance verification on HEAD 812ddbc3aed901f77385830432216598f8843e4c. ToolRun 9284154363a11646773177b11c5098b4 passed all lint/docs stages; full tests had 60208 passes and four failures. test_no_undo_on_shared_monkeypatch_fixture and test_session_sandbox_seal_is_not_first_test fail from tests/ace/tui/test_log_panel_keymap.py:331 monkeypatch.undo(), introduced by phase .5 and already described in note #1. Both reproduce serially; implicated files match HEAD and a git-show HEAD AST scan confirms the violation. Evidence: file:explicit:b98e04146ed513bd467181fd. No new task because this active epic owns the introducing phase.

[2026-11-05T23:14:18Z · sase-1qz.6.1.4.1.land] DISCOVERED ISSUE (corroboration, sase-1qz.6.1.4.1.land): still reproduces on later HEAD fb61982a41 — .venv pytest tests/test_pytest_isolation_guards.py fails test_no_undo_on_shared_monkeypatch_fixture (tests/ace/tui/test_log_panel_keymap.py:331 monkeypatch.undo()) and test_session_sandbox_seal_is_not_first_test (passed=1 failed=1). The same failure was proposed as follow-up by sase-1qz.6.1.4.1.2 note #2, sase-1qz.6.1.4.1.5 note #1, sase-1qz.6.1.4.1.6 note #1 (and sase-1rd.2 note #1); consolidated here per notes #1-2 since phase sase-1ra.5 introduced it. No separate task created.

[2026-11-06T16:27:32Z · sase-1qz.6.1.land] DISCOVERED ISSUE (corroboration, sase-1qz.6.1 land): the phase sase-1ra.5 offender tests/ace/tui/test_log_panel_keymap.py:331 monkeypatch.undo() still reproduces on HEAD acc6f78422 — .venv pytest tests/test_pytest_isolation_guards.py gives 1 failed/1 passed (test_no_undo_on_shared_monkeypatch_fixture names that line). Independently proposed as follow-up by sase-1qz.6.1.5 note #2, sase-1qz.6.1.6 note #1, and sase-1qz.6.1.7 note #1 (full check ToolRun 8670dce88cf1ee2f7a18c8de17c26943 NEW test_session_sandbox_seal_is_not_first_test + KNOWN no_undo guard). Consolidated here per notes #1-3; no separate task created.

[2026-11-06T17:49:00Z · sase-1rd.land] DISCOVERED ISSUE (sase-1rd landing): consolidating PROPOSED FOLLOW-UP entries from sase-1rd.1 note #2, sase-1rd.2 note #1, sase-1rd.3 note #2, and sase-1rd.4 note #1. On clean sase HEAD d44032ad79, the isolation guard module again fails test_no_undo_on_shared_monkeypatch_fixture and test_session_sandbox_seal_is_not_first_test, naming tests/ace/tui/test_log_panel_keymap.py:331 monkeypatch.undo(). Combined focused run: 2 failed, 4 passed in 41.99s; marker audit and screenshot prepare-error node both passed. Verified phase sase-1ra.5 owns introducing commit 45bcf6fe398. No duplicate task created.

[2026-11-06T20:45:20Z · sase-1rg.land] DISCOVERED ISSUE (corroboration, sase-1rg land): PROPOSED FOLLOW-UP entries sase-1rg.2 note #1, sase-1rg.9 note #1, and sase-1rg.10 note #2 all report the phase sase-1ra.5 offender tests/ace/tui/test_log_panel_keymap.py:331 monkeypatch.undo(). It still reproduces on HEAD 15c1743fdf: .venv pytest tests/test_pytest_isolation_guards.py::test_no_undo_on_shared_monkeypatch_fixture gives 1 failed. Consolidated here per notes #1-5; no separate task created.

[2026-11-07T10:09:53Z · sase-1qz.land] DISCOVERED ISSUE (supplementary, sase-1qz.land): tests/test_pytest_isolation_guards.py::test_no_undo_on_shared_monkeypatch_fixture and ::test_session_sandbox_seal_is_not_first_test still fail deterministically on master f5124b3310 (sase tool run 72dc8c62653f598b0d866b6b748e3c6d, full-suite escalation): the offender is still tests/ace/tui/test_log_panel_keymap.py:331 calling monkeypatch.undo(), added by 45bcf6fe39 (sase-1ra.5). Also reported by sase-1qz.7; every just check that escalates to the full lane stays red until it moves to monkeypatch.context().

[2026-11-07T11:56:43Z · sase-1r2.6] TAKEN OVER by sase-1r2.6: the monkeypatch.undo() offender at tests/ace/tui/test_log_panel_keymap.py:331 (flagged by test_no_undo_on_shared_monkeypatch_fixture in every Full CI test lane and Master Gate test (7)). No live sase-1ra agent found, so full-ci repaired it in place: scoped the two Path blocks in test_keymap_registry_load_warms_defaults_before_first_keypress with monkeypatch.context() instead of monkeypatch.undo(); guard suite 3 passed and sase tool run check verdict pass (run da90e44f274c631236968981686b695e). No sase-1ra bead edits made.

[2026-11-11T21:54:39Z · research.4a.cld] DISCOVERED ISSUE (research.4a.cld, 2026-11-11): phases sase-1ra.1 (sase-zo fix) and sase-1ra.7 (sase-1r4 Python half) are CLOSED done but their code never reached master. No SASE_BEAD=[sase-1ra.1] or [sase-1ra.7] commit exists on origin/master, and source_revision_moved and tests/main/test_project_ref_canonicalization.py are absent from every git ref. Both runs (athena artifacts ace-run/202611/04/20261104180108 and 20261104180113, provider muse) detached 'just check' with -H, then the staged monitor (sase-1ra.1--mon, sase-1ra.7--mon fwh140mxsd39) crashed at launch: 'MonitorError: tool run 7603580e…/dd4cfab4… already has a stop request; nothing to join'. Both ToolRuns show CAUSE stop_requested, 'stopped when that agent's turn ends unless joined'. The commit finalizer reported status success with carried_repo evidence, so the sase-1oh.4 stranded-close guard never fired. The verified work is STILL DIRTY on athena: sase_21 holds 3 files (patch_sync.py, workspace_handler_context.py, new tests/main/test_project_ref_canonicalization.py) and sase_29 holds 8 files (runner_failure_facts.py, source_skew.py, run_agent_runner_errors.py, run_agent_exec_finalize.py, _run_agent_runner_shutdown_markers.py, plus 3 test files), both on base 0cc9fad474/99932634cd. Copies are in each run's main_diff.txt. 'sase repo list -p sase' still exits 2 on master. The join race itself was fixed by sase-1rg.6 (c65055eff6, 11-06), and 18p--code and 18v--code (11-05) hit the same error but were recovered by hand. Remediation: (1) salvage both diffs onto master and re-verify; (2) extend sase-1ra.8 so a predecessor whose carried_repo successor never adopted gets its closed bead reopened with a STITCH FAILED-style note naming the held workspace, mirroring sase-1oh.4. Also note this epic has had no live agent since the 2026-11-07 06:03 athena reboot (phases .8–.12 and land are stranded), so it needs 'sase bead work sase-1ra' to resume.

[2026-11-13T00:14:52Z · sase-1sd.land] COORDINATION (sase-1sd landing): (1) Remediation step (1) of the earlier sase-1ra note (salvage the stranded diffs) is done for sase_21: epic sase-1sd landed the sase-zo -p display-name fix as e072729599, verified it byte-identical to the sase_21 copy, and restored sase_21 clean. Per sase-1sd decision sase29_salvage=sase21_only, the sase_29 signature-skew diff (base 0cc9fad474, 7 modified + 1 untracked) was recorded in sase-1sd.1 note #2 and left untouched. (2) Phase sase-1sd.1 (note #3) re-proposed the carried_repo reopen guard, where a predecessor whose carried_repo successor never adopts keeps its bead closed, mirroring sase-1oh.4. Per sase-1sd decision reopen_guard=defer it stays with sase-1ra.8, as this epic's earlier note already requests, so no new task was created. (3) New task sase-1so (pid-less proc-backed running monitors never reconciled) is linked as related to sase-1ra.8's orphaned-monitor surface.

[2026-11-17T16:11:38Z · 1dg] COORDINATION (2026-11-17 backlog triage): this epic still has no live agent; phases .8-.12 and land are stranded since the 2026-11-07 reboot (resume with 'sase bead work sase-1ra'). The new backlog-chain epic leaves sase-1r4, sase-1qj, sase-12u, and sase-1jd with this epic. It also defers the overlapping stranded-work tasks sase-1sh (staged monitor from a failed turn never adopted; overlaps .8 staged_zombie), sase-1si (dead phase worker after failed finalizing; overlaps the .11 recovery policy), and sase-1sk (runner liveness/reaping; overlaps .12) until this epic closes or is canceled. Phases .8/.11/.12 should consider absorbing them.

[2026-11-27T15:15:04Z · 1h5] DISCOVERED ISSUE: phase sase-1ra.7 (Python half of sase-1r4, signature-skew TypeErrors classified as update skew) is CLOSED done, but its change never reached master. On master 6b58ad0fe2: no source_revision_moved anywhere in src/ or tests/ ('git log --all -S source_revision_moved' is empty), src/sase/axe/runner_failure_facts.py _SKEW_TYPE_NAMES/_SKEW_MESSAGE_PATTERNS have no TypeError signature shapes, and tests/axe/_test_runner_failure_facts_capture.py still asserts TypeError('signature mismatch') is not update skew. sase-1ra.7's note #3 describes the work as done while a full-suite check was still running under staged monitor fwh140, so the edits were likely never committed. Found by the 2026-11-27 tas

… and 50 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1ra.1](sase-1ra.1.md) | -p accepts a project's display name, alias, or key (sase-zo) | ✓ closed | small | 2026-11-04 | 1 | 0 |
| [sase-1ra.10](sase-1ra.10.md) | CI ratchet against post-provider first imports (sase-1jd) | ◐ in_progress | large | 2026-11-04 | 0 | 0 |
| [sase-1ra.11](sase-1ra.11.md) | Host-owned boot reconciler relaunches reboot-stranded epics once per boot (sase-1qj) | ◐ in_progress | large | 2026-11-04 | 0 | 0 |
| [sase-1ra.12](sase-1ra.12.md) | Zombie-epic report and host-owned land-agent liveness invariant (sase-12u) | ◐ in_progress | large | 2026-11-04 | 0 | 0 |
| [sase-1ra.2](sase-1ra.2.md) | A failed $EDITOR never deletes the typed draft (sase-1ce) | ✓ closed | small | 2026-11-04 | 1 | 1 |
| [sase-1ra.3](sase-1ra.3.md) | Pytest isolation: scrub SASE\_MODEL\_OVERRIDE and O(1) per-test homes (sase-1q3, sase-1qe) | ✓ closed | small | 2026-11-04 | 1 | 1 |
| [sase-1ra.4](sase-1ra.4.md) | FIFO fairness for pytest worker-token waiters (sase-1pw) | ✓ closed | medium | 2026-11-04 | 1 | 1 |
| [sase-1ra.5](sase-1ra.5.md) | False-red batch: cold keymap test, MRU provider pruning, AF\_UNIX path length (sase-1qu, sase-172, sase-1i6) | ✓ closed | medium | 2026-11-04 | 1 | 1 |
| [sase-1ra.6](sase-1ra.6.md) | Command-line panel pilot trio passes on apollo (sase-1al) | ✓ closed | medium | 2026-11-04 | 1 | 1 |
| [sase-1ra.7](sase-1ra.7.md) | Signature-skew TypeErrors are classified and explained as update skew (sase-1r4, Python half) | ✓ closed | medium | 2026-11-04 | 1 | 0 |
| [sase-1ra.8](sase-1ra.8.md) | Orphaned staged monitors settle and crashed members stay listed (sase-1r4, zombie half) | ◐ in_progress | medium | 2026-11-04 | 0 | 0 |
| [sase-1ra.9](sase-1ra.9.md) | sase-core auto-restart classifier gives signature skew an honest verdict (sase-1r4, core half) | ◐ in_progress | medium | 2026-11-04 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1ra: Next-ten task beads: honest update-skew failures, reboot recovery, and the false-red test backlog [in_progress]"]
    n1["sase-1ra.1: -p accepts a project's display name, alias, or key (sase-zo) [closed]"]
    n2["sase-1ra.10: CI ratchet against post-provider first imports (sase-1jd) [in_progress]"]
    n3["sase-1ra.11: Host-owned boot reconciler relaunches reboot-stranded epics once per boot (sase-1qj) [in_progress]"]
    n4["sase-1ra.11.1: Recover reboot-stranded epic work once per boot [in_progress]"]
    n5["sase-1ra.11.1.1: Rust boot-recovery policy and durable attempt contract [in_progress]"]
    n6["sase-1ra.11.1.2: Safely replace claims held by proven prior-boot dead owners [in_progress]"]
    n7["sase-1ra.11.1.3: Durable per-epic recovery execution and deduplicated notices [in_progress]"]
    n8["sase-1ra.11.1.4: AXE startup reconciliation with bounded recovery admission [in_progress]"]
    n9["sase-1ra.11.1.5: Verify the reboot incident and document watchdog replacement [in_progress]"]
    n10["sase-1ra.12: Zombie-epic report and host-owned land-agent liveness invariant (sase-12u) [in_progress]"]
    n11["sase-1ra.2: A failed $EDITOR never deletes the typed draft (sase-1ce) [closed]"]
    n12["sase-1ra.3: Pytest isolation: scrub SASE_MODEL_OVERRIDE and O(1) per-test homes (sase-1q3, sase-1qe) [closed]"]
    n13["sase-1ra.4: FIFO fairness for pytest worker-token waiters (sase-1pw) [closed]"]
    n14["sase-1ra.5: False-red batch: cold keymap test, MRU provider pruning, AF_UNIX path length (sase-1qu, sase-172, sase-1i6) [closed]"]
    n15["sase-1ra.6: Command-line panel pilot trio passes on apollo (sase-1al) [closed]"]
    n16["sase-1ra.7: Signature-skew TypeErrors are classified and explained as update skew (sase-1r4, Python half) [closed]"]
    n17["sase-1ra.8: Orphaned staged monitors settle and crashed members stay listed (sase-1r4, zombie half) [in_progress]"]
    n18["sase-1ra.9: sase-core auto-restart classifier gives signature skew an honest verdict (sase-1r4, core half) [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n4 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n0 --> n17
    n0 --> n18
    n3 -.-> n10
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n12 -.-> n13
    n16 -.-> n17
    n16 -.-> n18
    n17 -.-> n2
    n18 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1ra.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.1.md) | [sase-1ra.1](sase-1ra.1.md) | 0 |
| [bbugyi200.athena.sase-1ra.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md) | [sase-1ra.2](sase-1ra.2.md) | 1 |
| [bbugyi200.athena.sase-1ra.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.3/README.md) | [sase-1ra.3](sase-1ra.3.md) | 1 |
| [bbugyi200.athena.sase-1ra.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.4.md) | [sase-1ra.4](sase-1ra.4.md) | 1 |
| [bbugyi200.athena.sase-1ra.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.5/README.md) | [sase-1ra.5](sase-1ra.5.md) | 1 |
| [bbugyi200.athena.sase-1ra.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.6.md) | [sase-1ra.6](sase-1ra.6.md) | 1 |
| [bbugyi200.athena.sase-1ra.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.7.md) | [sase-1ra.7](sase-1ra.7.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`394ff93`](https://github.com/sase-org/sase/commit/394ff93ff5f35944596e349dee3e274d5290c083) | test(pytest): isolate per-test SASE homes | [sase-1ra.3](sase-1ra.3.md) | 2026-11-04 18:31:45 EST |
| sase | [`522b07a`](https://github.com/sase-org/sase/commit/522b07a009895c6f20b4a9db16b9f8103e3c2dfe) | fix(ace): preserve failed editor drafts | [sase-1ra.2](sase-1ra.2.md) | 2026-11-04 18:52:47 EST |
| sase | [`45bcf6f`](https://github.com/sase-org/sase/commit/45bcf6fe398e1a29e4d6985d820f1ccc9d9903d0) | test(false-red): fix keymap warmup, vcs mru mock, ipc socket path | [sase-1ra.5](sase-1ra.5.md) | 2026-11-04 18:58:37 EST |
| sase | [`02e93fd`](https://github.com/sase-org/sase/commit/02e93fd261505a8ff00342f48a1f4f8501786470) | test(ace): prebuild command-line grammar for panel pilot tests | [sase-1ra.6](sase-1ra.6.md) | 2026-11-04 19:18:03 EST |
| sase | [`0c67730`](https://github.com/sase-org/sase/commit/0c677302d95d9f1eb45c51b4697c2e978ac25393) | feat(tests): add fair FIFO worker-token leases | [sase-1ra.4](sase-1ra.4.md) | 2026-11-04 19:46:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18t][1] | Read current epic notes before recording the isolation regression from phase 1ra.5 | 1 |
| read-by | [agent:18y][2] | Check causal ownership of pre-existing verification failures | 1 |
| read-by | [agent:research.4a.cdx][3] | Separate fresh lifecycle defects from tasks already owned by active epics and investigate host safety candidates | 2 |
| read-by | [agent:research.4a.gem][4] | understand which task beads were already selected or worked in previous epic | 1 |
| read-by | [agent:research.4a.grk][5] | Need live next-ten/release epic scopes and whether prior picks are already owned | 2 |
| read-by | [agent:research.6j.final][6] | Checking whether the in-progress next-ten epic owns reboot recovery (sase-1qj) before recommending it elsewhere | 1 |
| read-by | [agent:research.6j.grk][7] | Need existing top-ten and backlog epic scopes before ranking bugs for a new sequential epic | 1 |
| read-by | [agent:sase-1ra.2][8] | Need parent epic notes and phase coordination constraints | 1 |
| read-by | [agent:sase-1ra.3][9] | Need the epic design decisions for its assigned phase | 1 |
| read-by | [agent:sase-1ra.5][10] | parent epic plan and design | 1 |
| read-by | [agent:sase-1rd.3][11] | Need existing follow-up ownership for the clean-base pytest isolation guard failures observed while verifying sase-1rd.3 | 1 |
| read-by | [agent:sase-1rd.4][12] | Confirm the existing tracker for pytest isolation guard failures reproduced on clean base | 1 |
| read-by | [agent:sase-1rd.land][13] | Need active epic ownership of the pytest isolation regression | 1 |
| read-by | [agent:sase-1rg.2--1][14] | Need to confirm the existing active epic tracking the clean-base pytest isolation regression before recording phase follow-up | 1 |
| read-by | [agent:sase-1rg.land][15] | Check sase-1ra.8 coordination with sase-1rg.8 held staged cleanup and isolation-guard follow-up routing | 2 |
| read-by | [agent:sase-1sd.land][16] | Check for existing carried_repo reopen guard notes | 2 |
| read-by | [agent:sase-1tz.3.1.land][17] | Check whether update-skew epic scope covers sase-1tz.3.1 follow-ups (atomic maturin install, lazy dev_update) | 1 |
| read-by | [agent:toobig-ae.agent_artifact_run_retention.0][18] | Check whether the continuation ancestry retention failure belongs on the retention sweep or false-red backlog epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18t/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18y/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.3/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.5/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rd.3/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rd.4/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rd.land.md
[14]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rg.2.md
[15]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rg.land/README.md
[16]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md
[17]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md
[18]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ae.agent_artifact_run_retention.0/README.md

<!-- sase:referenced-by:end -->
