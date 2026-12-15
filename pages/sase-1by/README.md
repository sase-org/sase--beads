# Bead: sase-1by — test\_tracked\_marker\_path\_passing\_sites\_are\_reviewed fails: finalizers/cli.py:\_target\_for\_dir and run\_agent\_directive\_metadata.py:session\_root\_tab are unreviewed

[Bead Pages](../README.md) / sase-1by

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1bn.land` · **Size:** small
**Created:** 2026-09-28 00:10:58 EDT · **Closed:** 2026-11-17 11:04:06 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:54:33Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-11-05T01:36:57Z by a +1 from @sase-1ra.6--4

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1mt][1] | Same path-passing audit test; sase-1by is session_root_tab/_target_for_dir, this bead is write_error_done_marker |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1mt/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed`

Found by the sase-1bn land agent while triaging the failures listed on sase-1bn note #2 (sase-1bf.land) and sase-1bn.7 note #2. Deterministic, not a flake: it fails identically at the pre-sase-1bn base b9cfa7386 and at master 52f7351ae (serial `.venv/bin/python -m pytest tests/test_agent_artifact_marker_path_passing_audit.py -o addopts=""`).

The static audit reports two tracked marker-path passing sites missing from the reviewed allowlist:

- `src/sase/finalizers/cli.py:_target_for_dir` — added by a0b25eea5 (sase-1b2.13, "sase final status run view"); epic sase-1b2 is closed, so this half has no owner.
- `src/sase/axe/run_agent_directive_metadata.py:session_root_tab` — added by 372ecc97c (sase-1bc.4, %tab directive); also recorded as a DISCOVERED ISSUE on active epic sase-1bc.

Fix: review each call site's marker-path handling (the audit exists so new sites are consciously reviewed) and add them to the reviewed allowlist, or change the site if the review finds a real problem. Not caused by sase-1bn (node rail), whose commits touch neither file.

## Notes

[2026-10-26T17:54:33Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed passes on HEAD (focused run), so both the _target_for_dir and the moved session_root_tab sites are now reviewed; Master Gate green at HEAD.

[2026-11-05T23:14:23Z · sase-1qz.6.1.4.1.land] Fixed at HEAD fb61982a41 (sase-1qz.6.1.4.1.land verification): tests/test_agent_artifact_marker_path_passing_audit.py passes in a focused run. The five recover_subject.py/recover_settle.py sites from the sase-1ra.6--4 +1 are reviewed, and ef11650ad4 (sase-1qz.6.1.4.1.6) added the read-only review for recover_confirm._read_successor_meta (the sase-1qz.6.1.4.1 note #1 recurrence was observed on 812ddbc3ae, before ef11650ad4 landed). Ready for triage to close as done.

[2026-11-06T17:49:05Z · sase-1rd.land] LAND FOLLOW-UP TRIAGE (sase-1rd): proposals sase-1rd.1 note #2 and sase-1rd.2 note #2 mention this marker-path audit on older recovery source. The exact audit passes at clean d44032ad79 (31.81s call). Your note #2 already identifies ef11650ad4 and reviewed recovery sites as the repair. Declined a new task and a failure +1 because this landing does not reproduce the failure.

[2026-11-17T16:04:06Z · 1dg] Backlog triage: the 11-05 reopen sites were reviewed by 7896ea657b and ef11650ad4 and the marker-path audit passes at HEAD. This guard re-fails by design when new unreviewed sites land — file a fresh +1 for new sites.

## +1 Evidence

> **+1** by `sase-1j6.land` · 2026-10-09 23:14:31 EDT
> **Observed since:** 2026-10-09 22:19:16 EDT
>
> sase-1j6 land check run on master 05bab368af (2026-10-09): the session_root_tab site moved to src/sase/axe/run_agent_directive_metadata_preserved.py in eff003d6a9 (passes at 3ba224b9c1, fails at eff003d6a9). The epic's own unreviewed site auto_restart/healer.py:_runner_log_tail is handled by the sase-1j6 child landing.

> **+1** by `sase-1j6.10.land` · 2026-10-10 13:42:31 EDT
> **Observed since:** 2026-10-10 13:05:03 EDT
>
> Reproduced on master e5e58ac3d5 (2026-10-10) from the sase-1j6.10 landing (proposed by sase-1j6.10.7 note #3): tests/test_agent_artifact_marker_path_passing_audit.py::test_tracked_marker_path_passing_sites_are_reviewed fails with left-extra 'src/sase/axe/run_agent_directive_metadata_preserved.py:session_root_tab' vs right-extra 'src/sase/axe/run_agent_directive_metadata.py:session_root_tab' (function moved in eff003d6a9). Also red in Master Gate 38067967749 test(3). Not caused by the auto-restart epic.

> **+1** by `sase-1jm.2.1.land` · 2026-10-10 16:28:57 EDT
> **Observed since:** 2026-10-10 16:12:56 EDT
>
> Reproduced on master 2c9f761210 (2026-10-10) while landing sase-1jm.2.1 (proposed by sase-1jm.2.1.5 note #1): the audit now reports src/sase/axe/run_agent_directive_metadata_preserved.py:session_root_tab as unreviewed while the allowlist still names run_agent_directive_metadata.py:session_root_tab, so the unreviewed session_root_tab site moved files but is still unreviewed. Not caused by sase-1jm.2.1.

> **+1** by `sase-1jc.land` · 2026-10-10 19:58:53 EDT
> **Observed since:** 2026-10-10 18:27:43 EDT
>
> Proposed by sase-1jc.7 note #4; reproduced by the sase-1jc land agent at master 77ad508a6c in isolation (deterministic, not a flake): the audit now reports src/sase/axe/run_agent_directive_metadata_preserved.py:session_root_tab as unreviewed while the allowlist still names run_agent_directive_metadata.py:session_root_tab (the site moved in a file split). Untouched by sase-1jc.

> **+1** by `sase-1ra.6--4` · 2026-11-04 20:36:57 EST
> **Observed since:** 2026-11-04 20:05:40 EST
>
> Post-close reproduction in sase tool run check 0ea4d12896bf1d703ba1b18ecdb64ea3 on HEAD 02e93fd (2026-11-05): the same path-passing audit node failed, now reporting five unreviewed sites in src/sase/agent/hijack/recover_subject.py and recover_settle.py. These are new recovery call sites, so the prior finalizer/session_root_tab entries are already fixed; the audit needs review for the new sites.

## Lineage

```mermaid
flowchart TD
    n0["sase-1by: test_tracked_marker_path_passing_sites_are_reviewed fails: finalizers/cli.py:_target_for_dir and run_agent_directive_metadata.py:session_root_tab are unreviewed [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:11m--1][1] | Need path-passing audit candidate to judge duplicate vs related | 1 |
| read-by | [agent:18y][2] | Check whether the current unreviewed recovery marker context already has a task | 1 |
| read-by | [agent:research.2v.grk][3] | Map current Master Gate failures to existing CI task beads | 1 |
| read-by | [agent:research.4a.grk][4] | Need 1ra.1 closeout, release/CI epic remainder, and candidate bodies truncated earlier | 4 |
| read-by | [agent:sase-1c1.4--1][5] | Need whether marker-path audit tracking bead is still open | 1 |
| read-by | [agent:sase-1j6.10.7][6] | Need whether sase-1by tracks session_root_tab path-passing rename | 1 |
| read-by | [agent:sase-1jc.land][7] | Check whether the current session_root_tab marker audit failure duplicates this task | 1 |
| read-by | [agent:sase-1ra.2][8] | Need existing tracking and reproduced evidence for check failures before recording phase follow-ups | 1 |
| read-by | [agent:sase-1ra.4--1][9] | Need the existing bead linked to the baseline flaky check red before recording phase follow-up | 1 |
| read-by | [agent:sase-1rd.land][10] | Check existing marker audit follow-up ownership | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.11m.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18y/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1c1.4.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j6.10.7/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.4.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rd.land.md

<!-- sase:referenced-by:end -->
