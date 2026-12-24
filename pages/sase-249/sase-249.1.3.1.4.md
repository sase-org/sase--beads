# Bead: sase-249.1.3.1.4 — Stop working and waiting runners without interrupting a commit

[Bead Pages](../README.md) / [sase-249.1.3.1](sase-249.1.3.1.md) / sase-249.1.3.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-249.1.3.md) · **Assignee:** `sase-249.1.3.1.4` · **Size:** medium
**Created:** 2026-12-24 03:56:24 EST · **Closed:** 2026-12-24 09:37:08 EST
**Plan:** [202612/stop\_canceled\_bead\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/stop_canceled_bead_agents.md)

## Description

runners: serialize the final check and first signal with hijack and the start of host finalization, withdraw waits and runner slots, verify tree death, and settle saved work. Test both race orders and survivors.

## Notes

[2026-12-24T14:36:16Z · sase-249.1.3.1.4] CONTRACT FOR LATER PHASES (members, reconcile, wire): how a runner is stopped

`stop_runner(target, *, deadline=None)` in `sase.agent.bead_stop` stops one agent that works, waits or queues. It rechecks, saves, signals, proves death, records and finishes the save by itself, so call nothing around it. It returns `StopResult`:
- `outcome` uses the report's words: `stopped`, `finishing`, `left_alone`, `ended`, or `running`. `running` means "try again later", and `reason` says why.
- `survivor_pids`: what still runs. `save`: the `SaveResult`.
- Repeat it for every target whose turn is not over, also for a target in state `cleanup` whose stop was interrupted (`target.turn.stopping`). It never raises, except `ValueError` for a gate or a monitor.
- `deadline` is a `time.monotonic()` value. A process keeps its 6 seconds to exit; with too little time left the result is `running` and the next call kills it.

Finish or stop, never both: `sase.turns.finish_boundary`
- The runner calls `begin_finish` before it finalizes: after the model's turn (deferred finalizers too), before it finalizes a handoff after a provider error, and before a deferred workflow review. `TurnStoppedError` means that the stop was first.
- A stop holds `finish_boundary()` for its last recheck, its record and the first signal, about 0.3 s with the 19,000 turns of sase on athena. Never save, wait or retry inside it. It is the hijack `target_index` lock.
- The finalizers of a monitor's prepared completion do NOT call `begin_finish`; that is left to members.

What a turn's facts now say
- `turn.finishing`: the runner recorded its finish. The verdict is `let_finish` even if the breadcrumb in the metadata is missing.
- `turn.stop`: the stop that went out to exactly this process. `turn.stopping`: it is not confirmed yet. Then the look says `running` or `cleanup`, and `remaining` is True, with or without a workspace claim.
- A stopped runner ends with outcome `stopped` and a `stop_reason` that names the bead. `settle.record_stopped` writes that for one that could not do it itself.
- `repair_saves` also records a stop that was interrupted before the bead was reopened, if the turn holds a workspace.

Waits: `withdraw_wait_for_bead_cancel` marks only the turn's own `waiting.json`; every reader asks `wait_is_withdrawn`. The marker is removed once the turn is over. Agents that wait FOR the canceled bead are not touched.

Hijack: a stop leaves a turn alone while a hijack has reserved it, and a hijack or latch of a turn that was told to stop is refused (`bead_canceled`).

Known limits
- A runner that started before this code landed has only the old breadcrumbs, so a cancel in the instant it begins to finish can still interrupt it. `wire` should let such runners end before it turns the setting on.
- A stop that was interrupted, on a turn without a workspace, whose bead was then reopened: the process gets its SIGTERM, but nobody kills it if it ignores that, and nobody writes its outcome.

[2026-12-24T14:36:54Z · sase-249.1.3.1.4] PROPOSED FOLLOW-UP: `sase tool run check` still cannot go green on athena — the same three tests in tests/core/test_disk_footprint_inventory.py fail on the clean base a1c6dd9a2e (already tracked by sase-22r; triage calls them NEW and names sase-21i).

[2026-12-24T14:37:08Z · sase-249.1.3.1.4] Built `stop_runner` in sase.agent.bead_stop: it saves a working, waiting or queued agent, checks it a last time, signals it, proves its whole process tree dead and records it as stopped. A turn now either finishes or is stopped, never both: the runner records its finish under the same short lock that the stop holds for its last check and first signal, also for deferred finalizers and for a handoff after a provider error. Waits and queue places are withdrawn so that no late release can wake them, and a hijack and a stop refuse each other. bead.cancel.stops_agents stays off, and nothing calls stop_runner yet.

Verified: 76 new tests with real core verdicts, Git repositories, claims and processes cover both race orders with a real runner process, a hijack before and after, every runner state, a late release, PID reuse, a refused signal, surviving children, a close deadline, and a crash after each step with and without a reopened bead. Breaking 27 safeguards one at a time made at least one test fail each time. Final sase tool run check (6e73a8acabadfd074221517e0a8f87e0): every lint stage passed, 21507 tests passed, and 3 disk-footprint tests failed, which fail the same way on the clean base a1c6dd9a2e (sase-22r). Not tried with a live agent, because the setting is off.

[2026-12-24T15:58:27Z · sase-249.1.3.1.4] PROPOSED FOLLOW-UP: a test race in tests/fakey/test_bead_change_e2e.py::test_an_interrupt_starts_one_follow_up_however_the_command_ends[when noted] — it failed once in the conflict-repair gate (tool run 6dfbfec924ed5e9fbfe7c63151df420e) at line 249, `prompt.index(HEADING)`: ValueError: substring not found. Not caused by this phase. The test releases the command once `note_is_saved` finds the note in the person's own clone, which is before the note is pushed. If the monitor settles before the push lands, the follow-up reads the shared store without the note, and its prompt has no BEAD CHANGED block. Rate: 1 failure in the gate; then 0 of 21 on this change and 0 of 19 on clean fca90e5a91 without any delay. Forced: a 10 s sleep before the one push that carries the note, in src/sase/bead/_sync_worker_run.py, gives the same error at the same line 2 of 2 times on clean fca90e5a91 and 2 of 2 on this change. Suggested fix: wait until the shared store has the note before releasing the command, and decide whether a follow-up that starts in that window should also lead with the note.
Also seen in that gate: tests/ace/tui/widgets/test_completion_add_key.py::test_cold_project_catalog_shows_no_hints (load_project_tag_catalog called 4 times). Triage calls it KNOWN but names no owner. It passed 5 of 5 reruns of the file on each tree; cause not found.

## Dependencies

- **Depends on:** [sase-249.1.3.1.1](sase-249.1.3.1.1.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-249.1.3.1.2](sase-249.1.3.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-249.1.3.1.6](sase-249.1.3.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-249.1.3.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md) | [sase-249.1.3.1.4](sase-249.1.3.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6dc3dd8`](https://github.com/sase-org/sase/commit/6dc3dd8bca980bb4cdfc5052e7baa504ae6212aa) | feat(bead): stop a canceled bead's agents without interrupting a commit | [sase-249.1.3.1.4](sase-249.1.3.1.4.md) | 2026-12-24 10:56:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--g][1] | Find an owner for the TUI startup size regression in sase-23j #125 | 1 |
| read-by | [agent:sase-249.1.3.1.4][2] | Look for new notes or changes before closing | 3 |
| read-by | [agent:sase-249.1.3.1.5][3] | Need epic decisions and sibling phase results for the members phase | 1 |
| read-by | [agent:sase-249.1.3.1.6][4] | Need sibling phase result for reconcile | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.6/README.md

<!-- sase:referenced-by:end -->
