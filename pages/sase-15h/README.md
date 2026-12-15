# Bead: sase-15h — sase-core flake: sudo\_runner fixture exec of fake sudo fails with ETXTBSY under parallel tests

[Bead Pages](../README.md) / sase-15h

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14s.land/README.md) · **Size:** medium
**Created:** 2026-09-21 12:58:10 EDT · **Closed:** 2026-11-01 22:38:57 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15e][1] | Adjacent sudo_runner test flake under parallel load in the same tests/ fixture tree; a fixture-level fix could collide |
| related | [bead:sase-19d][2] | adjacent sudo-under-parallel flake in sase-core sudo_runner; different node and repo, shared load-sensitive sudo path |
| related | [bead:sase-1po][3] | Adjacent shared fixture or index surface; the same root cause is not established. |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15e/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-19d/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1po/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-14s.10 (sase-core "split the ten largest Rust files" epic) as
a PROPOSED FOLLOW-UP; filed by the sase-14s land agent. Not caused by sase-14s: that
phase moved crates/sase_gateway/src/sudo_runner.rs into a sudo_runner/ module tree
verbatim (46 tests preserved); the fixture code is unchanged. Phase sase-14s.9 also saw
"one unrelated sudo_runner flake" pass solo on its just check rerun.

Repo: sase-core. Test (post-split path, sase-core 5154900):
crates/sase_gateway/src/sudo_runner/tests/dispatch.rs:93
`apt_get_shaped_command_uses_requested_cwd_without_sudo_chdir_option`.

Observation: failed once with ETXTBSY ("Text file busy") when the runner exec'd the
fixture's fake sudo script under a parallel `just check`; passed alone and on a full
rerun.

Likely root cause (code reading, not yet proven): `Fixture::new`
(sudo_runner/tests/support.rs:27-35, also the script writers near :468-478 and
tests/worker.rs:59-64/:109-110) writes an executable with `fs::write` and then execs it.
When another test thread forks a child (Command::spawn) while that write fd is open, the
child inherits the fd until its own exec (CLOEXEC only closes it at exec), so the
kernel refuses to exec the script with ETXTBSY. This is the classic fork/exec
text-file-busy race in multithreaded test binaries, distinct from the sudo_runner
flakes sase-15e (empty worker.pid) and sase-15f (cwd left behind).

Candidate fixes: retry the spawn on ETXTBSY in the test fixture, or serialize fixture
script writes against spawns with a shared lock. Confirm the mechanism first.

---

\## Flake report

- **Test:** `crates/sase_gateway/src/sudo_runner/tests/dispatch.rs::apt_get_shaped_command_uses_requested_cwd_without_sudo_chdir_option`
- **Repro:** `just check (sase-core ./scripts/check.sh all) under parallel load`

Failed once with ETXTBSY on fake-sudo exec in a parallel full-workspace just check; passed alone and on a full rerun on the same tree. Serial: not reproduced.

## Notes

[2026-11-02T03:38:57Z · sase-1qt.land] RESOLVED sase-15h - sase-core sudo_runner fixture ETXTBSY flake. Fixing commits: sase-core b0a63dc3 (every fixture script is published by write-temp + chmod + atomic rename under a process-wide spawn lock; per-spawn-attempt lock inside retry_on_etxtbsy; bounded ETXTBSY-only retry of 250 x 2ms at the spawn sites as a documented backstop) plus this tale's landing repair (host-finalized in the closeout turn, no SHA cited here): the two sites that ran command.status() under the lock (handoff.rs sudo_status and spawn_internal_root_executor) now spawn under the guard and wait outside it (status_with_etxtbsy_retry; the retry helper is typed as a spawn so a wait can no longer be wrapped), the inheritance test now has a real child hold the writer descriptor after the parent closes its copy, the retry test releases the writer only after the first failed attempt (no sleeps), and the bare result.is_ok() assertions print the Err. BEFORE: parallel sase-core checks failed fleet-wide with 'Text file busy (os error 26)' on fake-sudo/worker execs; b0a63dc3 phase measured the mechanism live (foreign inheritor of a closed writer). AFTER: sudo_runner module 58 passed; synchronized spawn_lock regressions (a live sudo child does not stall another fixture publication/spawn) fail when the lock is held through the wait and pass with the fix; 60 of 60 repeated runs (12 concurrent processes x 5 rounds, 24 busy loops) passed; sase-core check 141fcdc410d4549d8645dce189f6a0ab succeeded. Every argv, cwd, environment, timeout, cancellation and ledger assertion is unchanged.

FOLLOW-UP DISPOSITIONS (lander FOLLOW-UP TRIAGE, carried into this close): (1) sase-1qt.1 note 4 wheel-cache proposal DECLINED as a cache bug: cache key 86beb74a9a2d2d03ad7707e25660b915fd68d290bdf38141e327d120e4664d50 metadata names a CLEAN core b0a63dc3 (wheel sha256 9f33941aa12e...), which predates agent_prompt_select in 45c6a260, so the missing binding is expected; the cache refuses dirty trees and rechecks source identity after build, and no incorrect exact-identity hit was shown. (2) sase-1qt.2 notes 2 and 3 are ONE drain-accounting test-order issue (cold 9 failed/3 passed, 12/12 with sase.core.git_lock_facade preloaded), retained and routed as a DISCOVERED ISSUE to active global-state epic sase-j7 (.2/.4); no duplicate task was created. (3) The import-budget proposal (sase-1qt.2 note 3, referenced by notes 4/5) is RESOLVED as this epic's own integration work: cleanup contributed +3,036 eager bytes and clan navigation +2,269 against the unchanged 12,162,484 cap; fixed by deferring the agents_sync tree, now 11,893,483 bytes (epic note #3). Phase .3 proposed no follow-up; adjacent sase-15e and sase-15f stay separately owned and untouched.

[2026-11-02T14:27:52Z · sase-1qt.land--4] CORRECTION (2026-11-02 redo): The earlier note citing root check c3d751031ae96ebbfdca08ab1cfe32bc and core check 141fcdc410d4549d8645dce189f6a0ab describes verification on the prior tale workspace whose implementation was subsequently lost before host finalization; those runs do not prove the redo tree. Current redo evidence: linked sase-core check 4a9213fc94c163648a869096d3f07bd9 passed, and root check bfa36032ec65f99c78566f3df4a1a3a8 passed after the final lazy-import test patch corrections. No check-full was run. The spawn-only fixture guard, synchronized spawn-lock regression, deterministic child-held writer handshake, and repeatable sudo_runner evidence are recorded on reopened epic sase-1qt.

## +1 Evidence

> **+1** by `sase-1dm.land` · 2026-09-30 20:30:09 EDT
> **Observed since:** 2026-09-30 20:03:02 EDT
>
> Proposed by sase-1dm.3 (PROPOSED FOLLOW-UP note 1): during the sase-1dm.3 core-stats phase, a sase_gateway sudo_runner dispatch test failed once under the full parallel sase-core check with ETXTBSY invoking the fake sudo, then passed in isolation (46/46) and on a full-check rerun on the same tree. The phase diff (tool_run stats) does not touch sase_gateway.

> **+1** by `sase-1g4.land` · 2026-10-05 20:19:33 EDT
> **Observed since:** 2026-10-05 19:59:23 EDT
>
> Relayed by sase-1g4.land from sase-1g4.4 note #8 (2026-10-05): sase tool run check in sase-core (model-core phase, core 16095fcf + effort-completion test) failed once in sase_gateway with a sudo_runner dispatch 'Text file busy' error; the test passed alone on the same tree. The phase did not touch sase_gateway.

> **+1** by `sase-1h7.land` · 2026-10-08 01:15:57 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> Reproduced during the sase-1h7 landing (sase-core def5ad5b, 2026-10-08): sase_gateway sudo_runner::tests::dispatch::successful_run_uses_expected_sudo_order_and_cleared_environment failed under the full workspace test run with 'failed to invoke sudo: Text file busy (os error 26)' (dispatch.rs:58), then passed 3/3 in isolation.

> **+1** by `sase-1h8.13.1.land` · 2026-10-08 21:15:08 EDT
> **Observed since:** 2026-10-08 20:56:07 EDT
>
> Relayed by sase-1h8.13.1 land from phase sase-1h8.13.1.3 PROPOSED FOLLOW-UP #1 (2026-10-08): sase-core sase tool run check fe20a40d855b4ebef4cd0b355af94365 (view-core tree on 906570e8, load1~34) failed sase_gateway sudo_runner::tests::worker::timeout_terminates_process_group_and_records_failed_entry at worker.rs:24 'assertion failed: result.is_ok()' (230 passed, 1 failed); it passed alone on both the base and view-core trees, and the phase did not touch sase_gateway. The bare assert! hides the Err text, so ETXTBSY is not proven for this node, but it runs through the same Fixture::new write-then-exec fake-sudo path this bead names; a fixture fix should also make the assertion print the error.

> **+1** by `0zj` · 2026-10-11 06:26:27 EDT
> **Observed since:** 2026-10-11 05:12:16 EDT
>
> Independent repro 2026-10-11 on git_lock recovery work (sase-core git_lock domain, no sase_gateway edits). sase tool run check 407fc488ca2652ce600c1a5bb3fa6838: sudo_runner::tests::dispatch::successful_run_uses_expected_sudo_order_and_cleared_environment panicked at dispatch.rs:58 with failed to invoke sudo: Text file busy (os error 26). Isolated just test -p sase_gateway successful_run_uses_expected_sudo_order passed on the same tree.

> **+1** by `sase-1my.land` · 2026-10-19 14:06:48 EDT
> **Observed since:** 2026-10-19 13:50:27 EDT
>
> Relayed from sase-1my.4 PROPOSED FOLLOW-UP (note #1, 2026-10-19): sase-core ToolRun f8fa8d4a0fff21c80f864529159f3914 failed sudo_runner command_literal_chdir_flag_after_boundary_is_allowed with ETXTBSY (os error 26) under the parallel gate; the phase (PyPI headroom scripts/workflow) did not touch sase_gateway. Filed by the sase-1my land agent.

> **+1** by `sase-1q4.land` · 2026-10-31 07:32:09 EDT
> **Observed since:** 2026-10-31 07:14:37 EDT
>
> sase-1q4 land (from sase-1q4.3 note #1, epic sase-1q4 kwonly_core phase, 2026-10-30): the full parallel sase-core check for commit 18ad5fd6 failed sudo_runner::tests::worker::output_policy_none_keeps_ledger_empty at result.is_ok(), and the focused test passed alone on the same tree. Another parallel fake-sudo fixture failure; ETXTBSY was not separately confirmed in that output.

## Lineage

```mermaid
flowchart TD
    n0["sase-15h: sase-core flake: sudo_runner fixture exec of fake sudo fails with ETXTBSY under parallel tests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zj][1] | Confirm existing ETXTBSY sudo_runner flake before corroborating isolated-pass just check failure | 1 |
| read-by | [agent:research.24.cld][2] | research: outcome of split-epic follow-up triage | 1 |
| read-by | [agent:research.2g.final.f0][3] | Flake bead statuses and P0 epic state for P1 guardrails consolidation | 4 |
| read-by | [agent:research.30.cld][4] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.3y.cdx][5] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][6] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][7] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:research.5g.grk][8] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1j1.3][9] | confirm ETXTBSY sudo flake matches my check failure | 1 |
| read-by | [agent:sase-1my.4][10] | Cite existing flake beads for unrelated sase-core check failures | 1 |
| read-by | [agent:sase-1q4.3--1][11] | Check whether the concurrent sudo-runner fixture failure is the already-tracked ETXTBSY flake | 1 |
| read-by | [agent:sase-1qt.3][12] | Need sudo_runner ETXTBSY failure details and +1s | 1 |
| read-by | [agent:sase-1qt.land--4][13] | Prepare approved epic closeout notes | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0zj/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j1.3/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1my.4/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q4.3.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qt.3/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->
