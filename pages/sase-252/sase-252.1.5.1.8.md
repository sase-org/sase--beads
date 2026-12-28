# Bead: sase-252.1.5.1.8 — Prove recovery across process failures and document it

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.8` · **Size:** medium
**Created:** 2026-12-26 17:03:59 EST · **Closed:** 2026-12-27 09:02:55 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

exercise: test the whole path with real local processes and simulated boots, then update scheduler and notification references.

## Notes

[2026-12-27T14:01:32Z · sase-252.1.5.1.8] PROPOSED FOLLOW-UP: A recovery proc can relaunch an epic under the project "home" — when "sase bead work" runs in a leased checkout whose project cannot be inferred (a bare-git project whose checkout directory has another name than the project, no alias), resolve_vcs_launch_context (src/sase/bead/cli_work_context.py) returns None and launch_bead_work_agents falls back to the launcher for the current directory, which starts all agents of the epic in "home". SASE_RECOVERY_PROJECT names the right project and is not used for that; the guard only refuses if the project of the checkout is known and differs. Reproduced end to end with epic_rearm: the agents ran with claims in home.sase. An alias for the directory name avoids it.

[2026-12-27T14:01:45Z · sase-252.1.5.1.8] PROPOSED FOLLOW-UP: Maintenance commands can still drop entries of the workspace registry — sase workspace cleanup, repair and migrate load registry.json, work for a while, and save the whole file (src/sase/main/workspace_handler_maintenance_cleanup.py, _repair.py, workspace_handler_migration.py), so a checkout that an agent gets meanwhile is lost, and that agent then fails with "managed checkout identity could not be verified". record_workspace and remove_workspace had the same gap and lock the file now (_registry_lock in src/sase/workspace_provider/registry.py). Seen by reading.

[2026-12-27T14:01:55Z · sase-252.1.5.1.8] PROPOSED FOLLOW-UP: Guide candidate — "Restart your machine without losing agents": the facts are in docs/reference/automation/reboot-recovery.md, but no guide tells what to do before and after a planned restart. Best written once sase reboot exists.

[2026-12-27T14:02:55Z · sase-252.1.5.1.8] Verified: sase tool run check passed (11540a5d31f563b66eb820c1081aaf95: every lint gate, the docs build and the full test suite).

New end-to-end tests: tests/fakey/test_reboot_e2e.py and test_reboot_trouble_e2e.py, 8 scenarios. Agents are launched with sase run and sase bead work. The runners, the service host, the jobs, the core, Git and the bead store are real processes and files. Only the model is scripted, and the restart is simulated: all processes are killed, temporary files are removed, and the ended boot gets another name on disk. No machine was rebooted and no real provider was reachable. They passed 24 of 24 when three rounds ran at once.

Proved, after a shutdown and after a power cut without notes: an ordinary waiter, a swarm with local macros, a queued agent under a full limit, a timer that ran out while the machine was down, and an epic with a working phase, two waiting siblings and a waiting land agent. Each one kept its name, turn, clan, bead, claim and queue place, got one new process, was not let go too early, and asked the model once. There was one summary, and its command got the epic going again. A bead canceled on another machine meanwhile keeps its agent down. Also: a job that dies before each of the six launch steps, with and without another boot; two equal jobs beside all cleanup jobs; first start and an old casualty; three restarts in a row and a repeated one; missing provider and Git; the off switch; an epic from an older SASE through epic_rearm.

Fixed on the way:
- An agent with a bead waited forever if SASE does not manage the clone of the beads and that clone was behind (reboot/readiness.py).
- Every agent whose prompt uses a prompt-local macro failed before it reached the model, also without a restart (axe/run_agent_exec.py).
- Agents that got their first checkout at the same moment could lose their entry in the workspace registry and then fail, also without a restart (workspace_provider/registry.py, now under a lock).

Docs: new page reference/automation/reboot-recovery.md; the routines, notification, bead and guide pages no longer say that epic_rearm alone recovers agents. sase-core is unchanged. For the land agent: sase bead work also replaces siblings that are back and still waiting; they lose no work, and the new page says so. epic-symbols is clean. Three PROPOSED FOLLOW-UP notes are above.

## Dependencies

- **Depends on:** [sase-252.1.5.1.7](sase-252.1.5.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md) | [sase-252.1.5.1.8](sase-252.1.5.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c626591`](https://github.com/sase-org/sase/commit/c6265912243dca718448ed52459c1a110cdfccbe) | feat(reboot): prove the whole recovery after a restart, and document it | [sase-252.1.5.1.8](sase-252.1.5.1.8.md) | 2026-12-27 09:04:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--9][1] | See whether the live phase agent is repairing the red Master Gate test | 1 |
| read-by | [agent:sase-252.1.5.1.5][2] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.7][3] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][4] | Check for changes before closing | 4 |
| read-by | [agent:sase-252.1.5.1.land][5] | Need the child scope and notes | 1 |
| read-by | [agent:sase-252.1.6][6] | Notes that bind the commands phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md

<!-- sase:referenced-by:end -->
