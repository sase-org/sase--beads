# Bead: sase-252.1.5.1.6 — Start the same runner exactly once

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.6` · **Size:** medium
**Created:** 2026-12-26 17:03:58 EST · **Closed:** 2026-12-27 04:46:35 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

replay: transfer ownership to a detached runner, require proof of identity and reconcile each interrupted launch.

## Notes

[2026-12-27T09:19:41Z · sase-252.1.5.1.6] For service (.7) and exercise (.8): sase.reboot.replay has the two calls. bring_back(store, turn_dir, seconds=30) launches one agent whose row is pending with how=start; the key is the turn directory. It reads everything again first and saves a new decision if the agent must not start any more. settle_launches(store) finds out what became of launches that an earlier process left at starting, in the newest record and among the carried agents, and never waits. Call it first on every pass, and before the scan after a boot, because the scan cannot retire the boots while a carried launch is open. Each returns outcome back, starting, not_started, deferred or left, with a note in words. Both raise RebootStoreError if the saved state is of no use.

How one launch works: ~/.sase/reboot/launches/<id>.json is its record, and the launcher holds its lock until the claim has moved and the launch is granted. The runner (run_agent_runner_return.take_up_return, the first step of main) waits for that lock and goes on only if the launch was granted to its own PID and start time, for its own turn, and nobody stopped the agent. A launch that was closed before that never started anything and never will. After three launches that never began, the agent goes to the user. A runner that is alive gets 15 minutes to begin, because it may first wait for an update of SASE. bring_back checks reboot.recover_agents; settle_launches does not, so an agent that was launched already is never lost track of.

A failed launch leaves its reason in the launch record and in the row's note. No stop request is written to the turn: the process that was stopped never owned it, and such a request would keep the agent down after a brief lock failure. An existing stop is never cleared.

The stale-running sweep used to end a returned agent as killed: the cut-off note of its old process was still there once the agent had begun to work. It now ignores a note about an earlier process.

[2026-12-27T09:42:49Z · sase-252.1.5.1.6] Verified: sase tool run check passed in sase (c0d613aee9d3392eb65f602437bc6416, every lint gate plus the full test suite) and in sase-core (f1fe4885816b9ef3bdf2bf23ab84f787). 71 new tests in the three replay files use the real store, scan, core rules, claims and start files, and real detached processes, and count how many were created and how many began. A launcher that dies before the starting write, before the spawn, before and after the claim moves, and after the grant leads to one runner, with and without another boot in between. Also covered: six workers at once, a runner that comes too late, ends at once or vanishes, wrong or reused PIDs, two agents on slot 0 with one PID, a claim that changes hands, late stops and cancels, a full disk, a second restart within ten minutes, and three restarts in a row. The real runner boots again under its name and goes on with its wait, with and without a workspace. The replay tests passed 400 of 400 when repeated under load. The systemd scope around a runner keeps its PID and start time. sase-core got an exact-launch claim transfer and append mode for the output file. No row is left for this phase in the Justfile; bring_back, settle_launches and ReturnResult have rows for sase-252.1.5.1.7.

[2026-12-27T09:46:35Z · sase-252.1.5.1.6] Closed by explicit `sase stitch create -B close` after create_commit landed 633e02f294 ("feat(reboot): start a cut-off agent again in its place, exactly once"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.5.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.5.1.1](sase-252.1.5.1.1.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.2](sase-252.1.5.1.2.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.4](sase-252.1.5.1.4.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.5.1.5](sase-252.1.5.1.5.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.7](sase-252.1.5.1.7.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md) | [sase-252.1.5.1.6](sase-252.1.5.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@8165eb6`](https://github.com/sase-org/sase-core/commit/8165eb6cf5fe9e0bb68d0230ce504bd055e7f4c9) | feat(agent-launch): move the claim of one launch and append to its log | [sase-252.1.5.1.6](sase-252.1.5.1.6.md) | 2026-12-27 04:44:04 EST |
| sase | [`633e02f`](https://github.com/sase-org/sase/commit/633e02f2941f0d591d286cc26169ada4347aae33) | feat(reboot): start a cut-off agent again in its place, exactly once | [sase-252.1.5.1.6](sase-252.1.5.1.6.md) | 2026-12-27 04:45:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.5][1] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][2] | Check for changes before closing | 2 |
| read-by | [agent:sase-252.1.5.1.7][3] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][4] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
