# Bead: sase-252.1.1 — Every deliberate stop says so

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.1` · **Size:** medium
**Created:** 2026-12-26 11:37:10 EST · **Closed:** 2026-12-26 14:08:26 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

stops: find every place that stops an agent or watched command on purpose, make each one record the request first, and add a test that catches new ones.

## Notes

[2026-12-26T17:13:13Z · sase-252.1.1] SIGNAL SENDERS (full list with counts and reasons: tests/test_stop_senders.py, which fails on a new or changed sender).

Can stop an agent runner, and how each saves its request first:
- request_user_kill and its two signal helpers (CLI, TUI, name wipe, plan reject, bead cancel): write_user_kill_intent. Already did.
- TUI background escalation and persist-cleanup, bead-cancel finish, hijack stop: the request was saved by the stage before. Already did.
- agent/partial_launch.py (also used by bead work rollback): saved nothing. Now record_launch_rollback.
- bead/cli_work_cleanup.py PID-only fallback: saved nothing. Removed: every caller passed results as well, and a bare PID has no place for a request.
- agent/launch_spawn.py: Rust stops a new child whose workspace claim fails. Saved nothing. Now saved in the claim callback, and dropped before the same launch is retried in the same artifacts directory.
- agent/hijack/_recover_confirm_rollback.py: stopping a failed successor saved nothing. Now saved; if that fails nothing is stopped (state intent_failed).
- Mentor, CRS, fix-hook and summarize-hook agents, stopped by the PID in a Patch suffix (ace/hooks/processes.py, hints/_mentors.py, _mentor_review.py) and the CRS claim-failure path in workflows_runner/starter.py: saved nothing. Now stop_review_agent / record_review_agent_stop.

Can stop a watched command's supervisor:
- procs stop_named_proc (proc kill, monitor stop, tool stop, wipe, launch admission): request_proc_stop. Already did.
- Failed proc starts (3 paths in procs/submission.py): saved nothing. Now request_proc_stop with stop_reason "failed start".
- Legacy proc rows: now stamp stop_requested_at. Legacy monitors without a proc row: now ensure_user_kill_intent, which keeps a hijack's own marker.

If a request cannot be saved: a person's stop goes ahead and says so (agent kill, proc kill, monitor stop, TUI toast, log). Hijack, exact-monitor and name-wipe stops signal nothing.

NOT requests, on purpose: scope sweeps, provider descendant reaping, and leftover process groups of a dead supervisor. Nobody asked for those stops.

[2026-12-26T19:08:04Z · sase-252.1.1] PROPOSED FOLLOW-UP: symvision fails in a workspace where sase-bob was never opened — `sase tool run check` stopped with 6 "external repository does not reference symbol" errors in agent/host_completion.py, agent/bead_binding.py and bead/approved_launch.py, files this phase did not touch. Running `sase repo open sase-bob` fixed it with no code change. The lint could open the checkout itself or say that it is missing.

[2026-12-26T19:08:26Z · sase-252.1.1] Every place that can stop an agent runner or a watched command's supervisor now saves its request before the signal; the full sender list is in the earlier note. Repaired: partial-launch and bead-work rollback, a lost workspace claim at spawn, hijack-recovery rollback, mentor/CRS/hook agents, failed proc starts, legacy procs and monitors. tests/test_stop_senders.py lists all signal call sites and fails on a new one; tests/test_stop_requests.py covers each repair with real processes, including targets that had already exited. Verified: sase tool run check succeeded (run 5fc6985d44a9f2526df5957f72d2b332).

## Dependencies

- **Blocks:** [sase-252.1.4](sase-252.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.1/README.md) | [sase-252.1.1](sase-252.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fe7f2fa`](https://github.com/sase-org/sase/commit/fe7f2fae5ecf6fdb80ac52efce8e088589237da8) | feat(agent): record every deliberate stop before the signal | [sase-252.1.1](sase-252.1.1.md) | 2026-12-26 14:10:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | See which reboot phases are landing during the release window | 2 |
| read-by | [agent:sase-252.1.1][2] | Check for changes before closing | 2 |
| read-by | [agent:sase-252.1.4][3] | Read the remaining handoff notes for the records phase | 2 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
