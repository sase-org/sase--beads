# Bead: sase-252.1.5.1.1 — Save the inputs for one runner

[Bead Pages](../README.md) / [sase-252.1.5.1](sase-252.1.5.1.md) / sase-252.1.5.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.5.md) · **Assignee:** `sase-252.1.5.1.1` · **Size:** medium
**Created:** 2026-12-26 17:03:55 EST · **Closed:** 2026-12-26 21:40:15 EST
**Plan:** [202612/recover\_waiting\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/recover_waiting_agents.md)

## Description

capture: persist a private, validated start file for each launch and preserve one-shot inputs across loss of temporary storage.

## Notes

[2026-12-27T01:23:01Z · sase-252.1.5.1.1] Verified: `sase tool run check` passed (run 6f0459fa77cfc9525c50f63a4f561fc6: every lint gate plus the full test suite, which the Justfile change selects). The run before it had 71,112 passes and 3 source-audit failures from this change, fixed since. `sase bead epic-symbols sase-252.1.5.1.1` is clean.

What exists now:
- Every launch writes a private `runner_start.json` (0600) beside `agent_meta.json`. It counts only after the launcher confirmed the launch, including its claim, and the runner completed its boot. Undone launches are ruled out for good.
- `agent_meta.json` carries `runner_start_id`, preserved over lean and code-refresh execs, which tells an old launch from a broken new one.
- For inventory (.4): `sase.agent.runner_start_read.read_runner_start(dir)` returns ready, legacy, missing, unfinished, undone, invalid or unreadable, with a reason that never quotes a saved value.
- For replay (.6): `sase.agent.runner_relaunch.prepare_runner_relaunch(start)` returns the prepared process and its environment. It starts nothing and takes no claim: detaching, the claim transfer and the attempt handshake are still replay's.
- A new launch variable has to be sorted in `sase.agent._runner_start_values`. An unsorted one makes that launch ineligible for automatic replay.

Tested with real launched processes (ordinary, deferred, home, session member, swarm with local macros, epic phase): temporary files removed, then booted again from the start file to the same facts. The five new --epic-symbol rows in the Justfile are keyed to .4 and .6.

[2026-12-27T02:40:15Z · sase-252.1.5.1.1] Closed by explicit `sase stitch create -B close` after create_commit landed f599d1b7f5 ("feat(agent): save what it takes to start a runner again"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.5.1.1` if more work remains.

## Dependencies

- **Blocks:** [sase-252.1.5.1.4](sase-252.1.5.1.4.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.5.1.6](sase-252.1.5.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.5.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md) | [sase-252.1.5.1.1](sase-252.1.5.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f599d1b`](https://github.com/sase-org/sase/commit/f599d1b7f5212fe5b3a4dff53420ba0a2301bd5d) | feat(agent): save what it takes to start a runner again | [sase-252.1.5.1.1](sase-252.1.5.1.1.md) | 2026-12-26 21:39:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.5.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-252.1.5.1.3][2] | Check what the earlier phases landed | 1 |
| read-by | [agent:sase-252.1.5.1.4][3] | Context for phase inventory | 1 |
| read-by | [agent:sase-252.1.5.1.5][4] | Need sibling phase notes for claims | 1 |
| read-by | [agent:sase-252.1.5.1.6][5] | Need sibling phase notes and handoffs for replay phase | 1 |
| read-by | [agent:sase-252.1.5.1.7][6] | Need sibling phase notes and handoffs for the service phase | 1 |
| read-by | [agent:sase-252.1.5.1.8][7] | Sibling phase notes for the exercise phase | 1 |
| read-by | [agent:sase-252.1.5.1.land][8] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.7/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.8/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md

<!-- sase:referenced-by:end -->
