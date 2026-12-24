# Bead: sase-249.1.3.1.3 — Cancel individual queued launches and close the gap before boot

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.3` · **Size:** medium
**Created:** 2026-12-24 03:56:24 EST · **Closed:** 2026-12-24 06:58:57 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

queue: inspect and cancel covered admission units through the journal even while blocked. Carry the original launch facts through dispatch and automatic strand recovery. Test mixed requests and a cancel before boot.

## Notes

[2026-12-24T11:58:36Z · sase-249.1.3.1.3] CONTRACT FOR LATER PHASES (runners, members, reconcile):

Queued launches
- `find_targets(...)` now also returns `.launches`. Each `LaunchTarget` has `.launch` (`LaunchFacts`), `.verdict` and `.beads_dir`. `inspect_bead_agents` lists them as `BeadAgent` entries.
- To cancel one: `sase.agent.bead_stop.launches.cancel_launch(target.launch, target.beads_dir)`. It asks the core rule again under the bundle's lock, so it needs no recheck first. It cancels only covered units and starts nothing. `False` means a coordinator holds the bundle; that coordinator cancels the unit itself within about 10 seconds. `True` does not prove the unit is gone, so look again.
- `cancel_launch` has no caller yet. Its --epic-symbol row in the Justfile is keyed to sase-249.1.3.1.6.

What the report shows for a launch
- State `launch`, outcome `running`: queued, or being handed to a runner. Key is `launch:<request>:<unit>`.
- State `starting`: the runner was spawned but has written nothing yet. Its key is already the turn's artifacts directory, so the key stays the same once the turn shows up.
- State `ended`, outcome `stopped`: canceled because of this bead.
- A unit that was sent to another machine is in `elsewhere`.

Launch facts at boot
- Launch admission (normal and scheduled-job dispatch) and automatic strand recovery pass the bead and the close known at launch to the runner. "The bead was open" is passed on too, so a cancel between dispatch and boot stops the runner.
- Runners from launch admission record `launch_unit` in agent_meta.json. It names the exact dispatch and settles one that broke off before its receipt was written.
- `reserve_strand_escalation_incident(deliberate=True)` is for a recovery that a person asks for; it runs in spite of the cancel.

Known limits
- If the launching process dies between the spawn and the receipt, and no runner ever appears, the unit stays pending until someone resumes the bundle. The plan asks for this.
- A strand recovery is not listed between its reservation and its successor's first metadata. It cannot start work after a cancel: the spawn or the boot refuses it.
- An agent sent to another machine still reads the close at its own boot, so a cancel in those seconds counts as known there.

[2026-12-24T11:58:43Z · sase-249.1.3.1.3] PROPOSED FOLLOW-UP: `sase tool run check` still cannot go green on athena — three tests in tests/core/test_disk_footprint_inventory.py fail the same way on the clean base 3bce24cead (already tracked by sase-22r; triage names sase-21i).

[2026-12-24T11:58:50Z · sase-249.1.3.1.3] PROPOSED FOLLOW-UP: tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_dynamic_bead_id_without_running_bead failed once in the full run 1399fa7bc3c0bd50746a5b9586816c25 because zsh could not write a here-document ("no space left on device") under /var/tmp. It passed three times alone afterwards, with 294 GB free. Triage called it NEW with no owner; the cause was the host, not the code.

[2026-12-24T11:58:57Z · sase-249.1.3.1.3] Queued launches of a canceled bead are now canceled one unit at a time, even while they wait on a dependency or a hold, and other units in the same request stay queued. Works through the running coordinator and for a bundle nobody is working on. A cancel between dispatch and boot now stops the runner, for launch admission and for automatic strand recovery; a launch a person makes after the cancel still runs. The read-only look lists queued and just-spawned launches.

Verified: 28 new tests with real core verdicts cover a blocked mixed request, a lost coordinator, a busy bundle, a reopened bead, a broken-off dispatch, a cancel before boot on both paths and a deliberate relaunch. Disabling each of five parts of the change makes matching tests fail. Final sase tool run check (1399fa7bc3c0bd50746a5b9586816c25): every lint stage passed, 70259 tests passed, 4 failed. Three disk-footprint tests fail the same way on the clean base (sase-22r). One zsh completion test hit "no space left on device" and then passed three times in a row. Not tried with a live agent: bead.cancel.stops_agents is still off.

## Dependencies

- **Depends on:** [sase-249.1.3.1.1](sase-249.1.3.1.1.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.6](sase-249.1.3.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md) | [sase-249.1.3.1.3](sase-249.1.3.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2a81035`](https://github.com/sase-org/sase/commit/2a81035754c92a0b585afa42be53caed6fc14afc) | feat(bead): cancel queued launches of a canceled bead | [sase-249.1.3.1.3](sase-249.1.3.1.3.md) | 2026-12-24 07:00:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-249.1.3.1.2][1] | Check whether the parallel queue phase edits shared bead_stop files | 1 |
| read-by | [agent:sase-249.1.3.1.3][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-249.1.3.1.4][3] | Contract notes of the queue phase | 2 |
| read-by | [agent:sase-249.1.3.1.5][4] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.6][5] | Need sibling phase result for reconcile | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md

<!-- sase:referenced-by:end -->
