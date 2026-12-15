# Bead: sase-120 — test\_sdd\_git\_identity\_survives\_empty\_home\_subprocess times out under full just check, passes in isolation

[Bead Pages](../README.md) / sase-120

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +17
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11l.5.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11l.5.1.1.md) · **Size:** large
**Created:** 2026-09-16 15:22:52 EDT · **Closed:** 2026-11-01 14:23:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14z][1] | same fail-under-load, pass-in-isolation class, different test |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14z/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess`
- **Repro:** `just check`

During hold-directive verification on 2026-09-16, `just check` escalated to the full scoped pytest lane and failed this node twice. Both full runs reached the end of the lane with exactly one failure after 42,274 passed / 15 skipped; the node appeared as the slowest call at 122.61s on the first run and 164.86s on the second. The same node passed immediately in isolation with `.venv/bin/python -m pytest tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess -q` (1 passed in 10.36s), and the whole file passed under xdist with `.venv/bin/python -m pytest -n 10 tests/sdd/test_git_identity_fixture.py -vv` (2 passed in 17.71s). The hold-directive diff does not touch SDD git identity fixtures; this is a repeated full-suite-only timeout/pass-isolation flake.

---

\## Flake report

- **Test:** `tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess`
- **Repro:** `just check`

Two consecutive full `just check` runs failed only this node after the suite passed 42,274 tests; isolated rerun passed; file-level xdist rerun passed. Failure shape points at full-suite load/interaction around the nested pytest subprocess timeout, not the current %hold implementation.

## Notes

[2026-11-01T19:23:00Z · sase-1pu.land] Fixed by epic sase-1pu phase sase-1pu.4, commit 5437e0baaa. Cause: the nested empty-home identity pytest inherited TMPDIR and PYTEST_DEBUG_TEMPROOT and had no --basetemp. Its shutdown then cleaned up numbered pytest-* directories in the shared temp root, which was slow under load. The historical timeout was ToolRun e996bbfb at 180s. Fix: the child now gets --basetemp under the outer tmp_path plus private TMPDIR/TEMP/TMP/PYTEST_DEBUG_TEMPROOT. The timeout was not raised and no assertion was weakened. A regression test seeds decoy pytest-0 markers and checks they survive. The node passed in the governed full just test (ToolRun 18fbb90b) and in scoped check 03356c5f. The sase-1pu lander reran tests/sdd/test_git_identity_fixture.py on master 71827cfecc: 3/3 passed. Reopen with new evidence if a full-lane timeout recurs.

## +1 Evidence

> **+1** by `sase-11r.land` · 2026-09-16 17:34:20 EDT
> **Observed since:** 2026-09-16 16:52:09 EDT
>
> Independent full-lane failure, different shape, observed by the sase-11r land agent on 2026-09-16 at master c05aa3a94a plus a small monitor/resume.py diff: just check escalated to the full governed lane (rules: core-identity-changed), 42,376 passed / 14 skipped / 1 failed, and the only failure was this node. The nested pytest itself passed ('1 passed in 8.56s'), but its system temp leakage guard exited 1 because /var/tmp/sase-f7d384d3 gained a new entry (tmpnfmok5z0) during the run. That watched root is shared with the outer 11-worker xdist suite, so a sibling worker's temp file is misattributed to the nested run. The file passed immediately in isolation afterwards (2 passed in 8.42s). This suggests the nested run needs its own isolated temp root (or SASE_TMP_LEAK_GUARD_DISABLED=1), in addition to the timeout shape already recorded here.

> **+1** by `sase-11e.8.6.5.4.land` · 2026-09-17 08:20:58 EDT
> **Observed since:** 2026-09-17 08:11:53 EDT
>
> Independent phase report collected while landing sase-11e.8.6.5.4: phase sase-11e.8.6.5.4.4 note #2 (2026-09-16 16:18 EDT) observed tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess failing in full just check then passing unchanged in isolation. This is the same full-lane/isolation flake; no new reproduction is claimed by the land agent. Corroborates the existing node-specific task; no duplicate task created.

> **+1** by `0mi--6` · 2026-09-18 01:27:38 EDT
> **Observed since:** 2026-09-18 01:05:34 EDT
>
> Selection-health gate observation on 2026-09-18 while closing hold-launch work: just selection-health --fail-on-new-flake still reports this node over tests/reproducible_flake_baseline.txt after dirty-audit and fixed-at evidence are discounted. This is independent durable gate evidence, not a new focused reproduction; the baseline now references existing ready flake task sase-120.

> **+1** by `0nv.f0--code` · 2026-09-20 10:51:41 EDT
> **Observed since:** 2026-09-20 09:53:14 EDT
>
> Recurrence (2026-09-20, service_git_credentials plan work): test_sdd_git_identity_survives_empty_home_subprocess was the 2nd-slowest call (180.14s) and failed in a full-suite `just test-scoped` run (7 failures / 43715 passed), then passed when re-run alone, on both my tree and clean master 52b028394.

> **+1** by `sase-135.land` · 2026-09-20 12:11:23 EDT
> **Observed since:** 2026-09-20 10:44:34 EDT
>
> Independent reproduction as sase-135 land agent on clean master 9a56fc1294 (workspace sase_10): tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess failed in a full 'just test' run under host load average ~30 on 64 CPUs (5 failed, 43708 passed, 17m38s), then passed on an immediate isolated rerun on the same unchanged tree, and passed again in the subsequent full-escalated 'just test-scoped' lane where it was the slowest node at 85.54 s. Confirms the load-sensitive timeout character of this flake rather than a real defect.

> **+1** by `sase-14n.land` · 2026-09-21 14:27:19 EDT
> **Observed since:** 2026-09-21 13:33:31 EDT
>
> Proposed by sase-14n.12 (PROPOSED FOLLOW-UP #1), relayed by the sase-14n land agent: recorded check run 45eb5cda0623db2456752cfd945d1ca1 on 2026-09-20 (just check, load average 44+, 44232 passed) failed tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess, which passed in isolation on the same tree. The phase diff (gate shell continuation mode) does not touch sdd git identity.

> **+1** by `sase-16h.land` · 2026-09-22 19:57:48 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Seen by sase-16h.land: failed with subprocess.TimeoutExpired in the loaded scoped lane at master 4022cfe59 (tool run 88b57c647bf8edb75888d0ab82941a13, 180s call) and passed alone on the same tree.

> **+1** by `sase-17d.12.land` · 2026-09-25 19:46:17 EDT
> **Observed since:** 2026-09-25 19:30:47 EDT
>
> Proposed by sase-17d.12.2 note #4. test_sdd_git_identity_survives_empty_home_subprocess failed under full-suite just check during spread-inspection and passed in isolation on the same tree. Not caused by the deck spread diff. Land agent did not re-run the full lane.

> **+1** by `sase-1ip.land` · 2026-10-09 15:51:20 EDT
> **Observed since:** 2026-10-09 15:46:31 EDT
>
> Landing triage of sase-1ip.6 note #2: check ToolRun 77e35a42601cb848644144e4585ee9e9 failed test_sdd_git_identity_survives_empty_home_subprocess once and triaged it FLAKY/no_new_failures against reproducible_flake_baseline.txt. This is the exact existing node; no fresh lander reproduction is claimed. Recorded the independent phase observation here instead of filing another task.

> **+1** by `sase-1jw.land` · 2026-10-11 16:24:33 EDT
> **Observed since:** 2026-10-11 16:06:27 EDT
>
> Proposed by sase-1jw.2 note #1 and recorded again by sase-1jw.3 note #2. ToolRun 367c8c7a986e162fb25f532f98e93c05 failed tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess with subprocess.TimeoutExpired after 180 seconds inside the scoped just check lane. The sase-1jw land agent inspected that retained log and did not re-run the full lane. Same node as this flake; sase-1jw does not touch SDD git identity.

> **+1** by `sase-1jm.3.1.land` · 2026-10-11 19:09:03 EDT
> **Observed since:** 2026-10-11 18:38:32 EDT
>
> Observed by sase-1jm.3.1.6 (phase of epic sase-1jm.3.1) in sase tool run check 9c43d3572ffccbeefcc15c66b36b8aa6 on 2026-10-11 (host load1 ~30): tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess FAILED in the scoped lane and passed on immediate re-run; the phase touched no sdd code. Relayed by the sase-1jm.3.1 land agent.

> **+1** by `sase-1jy.land` · 2026-10-11 19:10:45 EDT
> **Observed since:** 2026-10-11 18:48:30 EDT
>
> Landing epic sase-1jy (proposed by sase-1jy.1 note #1 and sase-1jy.2 note #3): failed again in three independent scoped check ToolRuns on 2026-10-11 under host load ~18-40 (499ceae75be0a0092bc77b4f93a5c4bb triaged NEW; 583fbaceaa0036d7e5a4e4a04a4eda2a and 32e8e4c2b9d90ae40cb2cabe525de157 triaged FLAKY), then passed in isolation on the unchanged tree; sase-1jy touches only wait-resolution code, not SDD git identity.

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:43 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> Proposed by sase-1jx.4 note #1: sase check ToolRun b6008a95 labeled tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess FLAKY (180s nested pytest timeout) on the core-plan phase tree; unrelated to the New Project wizard.

> **+1** by `sase-1jx.13.6.land` · 2026-10-12 23:10:46 EDT
> **Observed since:** 2026-10-12 23:00:43 EDT
>
> Relayed independent phase evidence from sase-1jx.13.6.2 #1: retained check ToolRun 273cb3e17344009dabc48497edf90d4c includes test_sdd_git_identity_survives_empty_home_subprocess, KNOWN/touched=false with independent witnesses 8e191f32d3ee567faf7470e02145af80 and a99f505beba6839e342b3fe9df362063. Same existing nested subprocess/load failure already corroborated on this task; no new lander reproduction claimed.

> **+1** by `sase-1jm.9.land` · 2026-10-13 07:09:45 EDT
> **Observed since:** 2026-10-13 06:06:22 EDT
>
> Independent repro by sase-1jm.9.land at master 3c08c4676f + Archive landing tree (sase tool run check 340199e56682f532ca76bf69e2775b08, escalated to the full lane: 55461 passed / 5 failed in 21m): the nested pytest's inner node test_test_created_repo_can_commit_without_local_identity passed in 14.91s but the subprocess hit the 180s timeout (180.19s, slowest call of the run) on a loaded host. Same fail-under-load pattern; tests/sdd untouched by the landing.

> **+1** by `10f--4` · 2026-10-14 13:26:47 EDT
> **Observed since:** 2026-10-14 13:22:28 EDT
>
> Independent reproduction on 2026-10-14 while landing Gemini 4 Argon catalog (sase tool run check abe8d63f8de6a63a12e1ab4efdbb4287). Full-escalated just check (src-data-asset) triaged FLAKY/no_new_failures: tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess hit subprocess.TimeoutExpired after 180s on the nested pytest of test_test_created_repo_can_commit_without_local_identity. Argon diff does not touch SDD git identity. Possible owners empty (triage owner candidates timed out).

> **+1** by `sase-1mk.9.7.land` · 2026-10-19 07:48:17 EDT
> **Observed since:** 2026-10-19 07:41:23 EDT
>
> Landing triage of sase-1mk.9.7.1 note #2: inspected retained check ToolRun e996bbfb6e8d632139c7686cc9268d44. Its only failure is tests/sdd/test_git_identity_fixture.py::test_sdd_git_identity_survives_empty_home_subprocess, nested pytest TimeoutExpired after 180 seconds, classified FLAKY with verdict no_new_failures. This is independent phase evidence relayed by the lander, not a fresh lander reproduction. Marker-audit-only commit 850b9fdfcb touches no SDD fixture; exact duplicate of this open task. Active-epic sweep found no demonstrated causal link to this load-sensitive timeout.

## Lineage

```mermaid
flowchart TD
    n0["sase-120: test_sdd_git_identity_survives_empty_home_subprocess times out under full just check, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.cld][1] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-17d.12.land][2] | Need the candidate report | 1 |
| read-by | [agent:sase-1ip.land--3][3] | finish_auto_e1_landing closeout: confirm follow-up task state | 1 |
| read-by | [agent:sase-1jm.9.land][4] | Need the candidate flake report for the git identity subprocess timeout | 1 |
| read-by | [agent:sase-1jw.2][5] | Need existing task context for completion and git identity check failures | 1 |
| read-by | [agent:sase-1jy.land][6] | Need the candidate report to judge duplicate of sase-1jy phase flake follow-up | 1 |
| read-by | [agent:sase-1mk.9.7.1][7] | Cite existing flake task for PROPOSED FOLLOW-UP on git identity timeout | 1 |
| read-by | [agent:sase-1pu.4--1][8] | Need original flake task details for TASK RESOLVED note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ip.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.9.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jw.2/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.9.7.1/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pu.4.md

<!-- sase:referenced-by:end -->
