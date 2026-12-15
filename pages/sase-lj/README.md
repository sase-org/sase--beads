# Bead: sase-lj — sase monitor start transfers the workspace claim from the newest lane member's pid, so a lane whose newest member is a settled monitor fails to start a second monitor

[Bead Pages](../README.md) / sase-lj

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ku.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ku.land/README.md) · **Size:** small
**Created:** 2026-08-13 19:07:19 EDT · **Closed:** 2026-08-14 10:47:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-l1][1] | epic 'A monitor an agent starts must actually run' owns the agent-started monitor start path and its plan (monitor_supervisor_survival.md) explicitly listed 'a monitor started BY a monitor member' as out of scope, noting its 'claim' phas... |
| related | [bead:sase-lb][2] | 'Workspace allocator hands a sase_<N> clone to a second agent while another agent is still RUNNING in it' is a different defect in the same workspace-claim subsystem; a fix here should not assume the allocator's claims are authoritative. |
| related | [bead:sase-ll][3] | the same exercise sequence hit both defects back to back on lane sase-ku.10; sase-lj is the claim-transfer failure that appears after this one is worked around with an explicit --lane. Both live in src/sase/monitor/start.py's lane/starte... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lb/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ll/README.md

<!-- sase:links:end -->

## Description

Discovered by epic sase-ku's exercises phase (sase-ku.10) and corroborated by the zo root-cause note on epic sase-ku. Filed by the sase-ku land agent; NOT caused by sase-ku (see root cause below).

SYMPTOM (two independent observations on lane sase-ku.10, 2026-08-13):
  1. 17:21:32Z - after a completed host-style monitor (e9m61z) on lane sase-ku.10, a second start created monitor brgjrd with starter_agent=sase-ku.10--mon and failed with stderr 'workspace #0 with pid 3700673 was not found'.
  2. 17:32:23Z - a retry with an explicit '--lane sase-ku.10' failed the same way: 'workspace #0 with pid 3702168 was not found'.
  3. The zo note on sase-ku records a third: sase-ku.10--mon-0 (artifacts 20260813132048, starter sase-ku.10--mon) failed at start with 'could not claim workspace: workspace #0 with pid 3700673 was not found' - a monitor started BY a monitor member.

ROOT CAUSE: src/sase/monitor/start.py:176-190. start_monitor() reads the NEWEST lane member's agent_meta.json ('raw_meta') and, when inherit_lane_workspace_claim is set and the cwd matches the lane workspace, unconditionally sets transfer_from_pid = raw_meta['pid'] and starter_agent = raw_meta['name']. There is no check that the newest member is a live agent runner rather than an already-settled monitor member. When the newest member is a '--mon' member, that pid is its DEAD supervisor's pid, so transfer_workspace_claim() at start.py:255-264 fails with 'workspace #N with pid <dead pid> was not found', _terminate_supervisor()/_teardown_failed_member() run, and start_monitor() raises MonitorError. The monitored command never runs.

PRE-EXISTING, NOT A sase-ku REGRESSION: git blame attributes 'transfer_from_pid = runner_pid' to b32167c31b ('feat(monitor): add monitor member lifecycle and supervisor process', epic sase-kp) and the surrounding guard to 44796037a5 / 10d3527dd5 - none of them sase-ku commits. sase-ku.4's transactional rewrite preserved the existing semantics.

SCOPE: decide the correct source for the claim transfer when the newest lane member is a monitor member. Options include skipping monitor members when picking the transfer source (walk back to the newest non-monitor member), verifying the recorded pid is alive before attempting a transfer (supervisor_is_alive()/process liveness already exists in src/sase/monitor/identity.py), or claiming fresh instead of transferring when the transfer source is not a live runner. Cover the regression with a test that starts a second monitor on a lane whose newest member is a settled monitor member.

## Notes

[2026-08-13T23:08:02Z · sase-ku.land] RELATED: sase-l1 — epic 'A monitor an agent starts must actually run' owns the agent-started monitor start path and its plan (monitor_supervisor_survival.md) explicitly listed 'a monitor started BY a monitor member' as out of scope, noting its 'claim' phase might fix it incidentally and that it was worth filing otherwise. Verified at master d9c685e86 that it did not: start.py:176-190 still has no liveness or member-kind check on the transfer source. sase-l1.4 ('The --next action survives a failed claim transfer', commit 90b26289f) makes the resulting failure less destructive but does not prevent it.

[2026-08-13T23:08:35Z · sase-ku.land] RELATED: sase-lb — 'Workspace allocator hands a sase_<N> clone to a second agent while another agent is still RUNNING in it' is a different defect in the same workspace-claim subsystem; a fix here should not assume the allocator's claims are authoritative.

[2026-08-13T23:17:36Z · sase-ku.land] RELATED: sase-ll — 'In-agent sase monitor start without an explicit --lane can resolve the wrong epic family parent'; observed in the same sase-ku.10 exercise sequence and in the same lane/starter resolution block of src/sase/monitor/start.py.

[2026-08-14T14:47:20Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). Each has a workaround or limited blast radius: sase-lj and sase-ll both fail loudly at start and both clear with an explicit --lane, and master has since landed a run of monitor claim/startup hardening (a54aec6ab transactional startup, 90b26289f claim-transfer follow-up preservation, b4542139a supervisor-ack gating, 3bb9bd1d1 stale-running claim release, 29cb7924a dead-supervisor reconcile); sase-kr is a missing smoke harness for a path that already has unit coverage. sase-lf IS still live -- test_start_monitor_promotes_a_bare_lane_and_runs_to_completion is one of the 12 reproducible flakes exceeding the baseline today -- but it is a single node against sase-jq's five and sase-lc's whole-mechanism fix, both of which stay open. Re-file sase-lj/sase-ll with a +1 if either recurs after the hardening, and sase-lf if it blocks a landing on its own.

[2026-08-25T22:00:05Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l1

[2026-08-25T22:00:06Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lb

[2026-08-25T22:00:08Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ll

## Lineage

```mermaid
flowchart TD
    n0["sase-lj: sase monitor start transfers the workspace claim from the newest lane member's pid, so a lane whose newest member is a settled monitor fails to start a second monitor [closed]"]
```
