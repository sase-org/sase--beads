# Bead: sase-1pg — test\_start\_monitor\_scrubs\_agent\_identity\_from\_the\_supervisor\_env fails deterministically on athena: supervisor env keeps SASE\_AGENT

[Bead Pages](../README.md) / sase-1pg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ou.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.land.md) · **Size:** large
**Created:** 2026-10-28 16:57:36 EDT · **Closed:** 2026-10-29 16:25:46 EDT

## Description

\## CI failure

- **Node:** `tests/monitor/test_monitor_start_supervisor.py::test_start_monitor_scrubs_agent_identity_from_the_supervisor_env`

Found by the sase-1ou land agent on 2026-10-28 in guarded check ToolRun 22bfd6827fb1ab3efcc70f0a3214bef3 on athena, at sase master 86c3250e69 plus a flake-baseline text edit only.

`tests/monitor/test_monitor_start_supervisor.py::test_start_monitor_scrubs_agent_identity_from_the_supervisor_env` fails deterministically at line 155: `assert 'SASE_AGENT' not in captured_env`. The env captured from the supervisor Popen still carries `SASE_AGENT`. A focused rerun failed, and it still failed with every `SASE_*` variable unset from the invoking shell. So it is not leaking from the agent session that ran it.

Neither the test nor `src/sase/monitor/start_launch.py` / `src/sase/procs/spawn.py` changed since 2026-10-10. Scheduled Full CI 40728370252 at 641dfbb588 did not report this node. Either a commit between 641dfbb588 and 86c3250e69 changed scrubbing indirectly, or something host-specific on athena feeds `SASE_AGENT` into the spawn env. The root cause is not identified, so this is sized large.

## Notes

[2026-10-29T10:49:17Z · sase-1pm.5.1.land] FOLLOW-UP TRIAGE from sase-1pm.5.1.land: sase-1pm.5.1.3 note #2 (ToolRun 1f27e5ba8e8253998b0479129f2e03d1) and sase-1pm.5.1.4 note #2 (check f93691ec, witness 08a3ec703c011e1cfebd914eddaa5095) independently reported the same supervisor-env and ack-marker nodes already owned here. Read the existing evidence: both tests intercept process-global Popen and count unrelated git subprocesses. No duplicate task or additional +1 on already-owned triage items; preserve this relayed evidence with its proposing phase IDs.

[2026-10-29T14:31:57Z · sase-1pm.land] Supplementary evidence relayed by sase-1pm.land: sase-1pm.1 note #1 and sase-1pm.2 notes #3/#4 proposed this same failure (supervisor env keeps SASE_AGENT; ack-marker kill test also red) on clean bases dd59c28f44 and bb5653cb7d, with and without the sase-1ll TERM pin. Still KNOWN in ToolRun eeb73f1a515e4861d489b940162e7b02 on the integrated tree that became master cddea47cc6. No duplicate task created.

[2026-10-29T20:25:46Z · sase-1pn.land] Verified fixed on master by 01dcc2e5f5: supervisor env capture now filters Popen calls by pass_fds and clears captured_env; ack-kill fake Popen passes unrelated git subprocesses through. At land-audit HEAD 7e562f58f8, both entire monitor start supervisor and ack files passed in a 128-test focused run, including both formerly failing exact nodes. This resolves sase-1pn.2 note #2 and the earlier phase follow-ups; no new task needed.

## +1 Evidence

> **+1** by `15j--code` · 2026-10-28 18:52:44 EDT
> **Observed since:** 2026-10-28 18:16:24 EDT
>
> Independent reproduction in sase tool run check ad59479950d0e0496d38d6cf5594c140 while implementing custom-gate stopped jump on athena: test_start_monitor_scrubs_agent_identity_from_the_supervisor_env still asserts SASE_AGENT not in supervisor env. This turn did not touch monitor spawn.

> **+1** by `sase-1ph.land` · 2026-10-28 22:06:37 EDT
> **Observed since:** 2026-10-28 21:51:36 EDT
>
> Relayed from sase-1ph.3 note #1 by sase-1ph.land. Reproduced on clean sase master 60a4fe8a92 (2026-10-28): this node and tests/monitor/test_monitor_start_ack.py::test_start_monitor_kills_a_supervisor_that_never_writes_the_ack_marker (assert 6 == 1 at line 472) both fail in isolation; both also failed in sase-1ph.3 ToolRuns 29c4b2417bb0dcc409b70b7315689be3 and clean-HEAD 8b1f2b6154a49cd37f8de6d9b1705377. Likely root cause, from a Popen-logging probe: the product scrub works. The supervisor spawn (.venv/bin/python ...) is launched with SASE_AGENT absent. Both tests monkeypatch the process-global subprocess.Popen, so they also capture unrelated git subprocesses that start_monitor now runs on athena (git rev-parse/status -- sdd/config remote.origin.url, plus one 'git -c rerere.enabled=false ... rev-parse --show-toplevel' with an explicit env that DOES carry SASE_AGENT). The scrub test merges every captured env, and the ack test counts every spawn (6). Fix direction: filter captured calls to the supervisor spawn (e.g. by pass_fds or argv), not the scrub code. The ack-marker node has the same cause, so no separate task was filed.

> **+1** by `sase-1pj.1.1.land` · 2026-10-29 04:57:06 EDT
> **Observed since:** 2026-10-29 04:39:52 EDT
>
> Relayed by sase-1pj.1.1.land from sase-1pj.1.1.1 notes #3/#4, sase-1pj.1.1.3 note #1, and sase-1pj.1.1.5 note #1 (KNOWN witness 08a3ec703c011e1cfebd914eddaa5095). Reproduced again on clean sase master cc32e69dbb on 2026-10-29: test_start_monitor_scrubs_agent_identity_from_the_supervisor_env (SASE_AGENT in captured env, line 155) and test_monitor_start_ack.py::test_start_monitor_kills_a_supervisor_that_never_writes_the_ack_marker (assert 6 == 1, line 472) both fail; the staged-handoff epic does not touch monitor spawn.

> **+1** by `sase-1pj.2.1.land` · 2026-10-29 14:23:20 EDT
> **Observed since:** 2026-10-29 13:41:30 EDT
>
> Independent reproduction by sase-1pj.2.1.land on clean master d8706bda92 (2026-10-29): tests/monitor/test_monitor_start_ack.py::test_start_monitor_kills_a_supervisor_that_never_writes_the_ack_marker fails in isolation (assert 6 == 1 at line 472); in sase tool run check 7e23cc702c8815786967d2c06541e352 the ack-kill node is KNOWN and test_start_monitor_scrubs_agent_identity_from_the_supervisor_env is FLAKY. Also relays the same proposals from sase-1pj.2.1.2 note #1, sase-1pj.2.1.3 note #1, and sase-1pj.2.1.4 note #1. The epic sase-1pj.2.1 did not touch monitor spawn.

## Lineage

```mermaid
flowchart TD
    n0["sase-1pg: test_start_monitor_scrubs_agent_identity_from_the_supervisor_env fails deterministically on athena: supervisor env keeps SASE_AGENT [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15j--code][1] | Need existing CI task reports before corroborating just-check failures | 1 |
| read-by | [agent:15w--3][2] | verify baseline failure matches current monitor supervisor scrub failure | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Classify added parent baseline findings against their actual recovery and close dates | 1 |
| read-by | [agent:sase-1ph.land][4] | Check whether sase-1pg covers the ack-marker monitor node | 2 |
| read-by | [agent:sase-1pj.2.1.land][5] | Need the candidate report for monitor start ack failures | 1 |
| read-by | [agent:sase-1pm.5.1.land--5][6] | Confirm the two follow-up dispositions recorded on the completed child epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15j.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15w.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ph.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.2.1.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pm.5.1.land.md

<!-- sase:referenced-by:end -->
