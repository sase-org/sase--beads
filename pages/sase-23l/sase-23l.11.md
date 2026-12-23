# Bead: sase-23l.11 — Prove the whole flow and document it

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.11` · **Size:** medium
**Created:** 2026-12-22 19:12:45 EST · **Closed:** 2026-12-23 10:47:53 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

prove: run the end-to-end and race tests against real processes, check the reminder's cost, and update the docs.

## Notes

[2026-12-23T15:19:28Z · sase-23l.11] PROPOSED FOLLOW-UP: an interrupt does not notice a process that left the command's process group — a child started with setsid keeps running while sase bead note -i says "Stopped" and restarts the agent in the same workspace. Reproduced with a real supervisor. The epic defines the check by process group, so this phase only documents the limit in docs/reference/work-units/bead-changes.md. Finding such processes through SASE_MONITOR_ID in their environment would also match SASE's own background workers, so naming them in the reply is probably safer than refusing to restart.

[2026-12-23T15:19:43Z · sase-23l.11] PROPOSED FOLLOW-UP: guide candidate — "Change what a running agent is doing" would serve a new user goal (leave a note, check that it was read, interrupt a monitor). The facts are on the new reference page docs/reference/work-units/bead-changes.md; docs rules keep the narrative out of existing guides.

[2026-12-23T15:47:39Z · sase-23l.11] PROPOSED FOLLOW-UP: +1 for sase-1ui with a new clue — tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check depends on the directory it runs from. Under bare pytest it fails in a workspace checkout for both this change and the clean base source, and passes for both from an export under the temp directory. Same Prettier 3.8.1 each time.

[2026-12-23T15:47:53Z · sase-23l.11] Proved the whole flow with real processes, fixed the two bugs that turned up, and wrote the docs and the decision record.

What now runs end to end (tests/fakey/test_bead_change_e2e.py, 14 cases): the detached runner, the agent's own sase commands, a person's commands from another checkout, monitor supervisors and the follow-up runners. Only the model is scripted. The cases cover every point in the plan's list, plus three that earlier phases left to this one: a person's command against a live agent, a staged monitor interrupted through a real adoption, and an agent restarted from the Add note dialog.

Fixed:
- `sase bead note -i` could answer "No agent is assigned to this bead" when the person's clone had not yet received the agent's claim. The replies after note, update, close and open used the same old copy. They now read the bead after the change is published.
- A change shown only by the recovery turn's prompt stayed Saved. It now reads Shown.

Docs: a new page, docs/reference/work-units/bead-changes.md, covers the delivery steps, interrupting, and turning on enforcement. The bead, monitor, finalizer, configuration and Claude pages link to it. The decision is decisions:live-bead-not-snapshot.

Verified:
- The 13 cases then written passed together, and all 14 passed three times more. The interrupt cases passed six times each in a separate soak: always exactly one follow-up.
- Cost with nothing new: the check takes 0.53 ms (median) and 0.92 ms at most over 52 real `sase bead` commands, plus about 0.7 ms to import. Whole-command timing varies by about 8 ms between identical runs, so it cannot show a difference this small.
- `sase tool run -k check` (run d43e265cdd868682161646a27fe00dab) exited 1 with three failed stages, all fixed since: the new strand was not tracked by git yet (validation and one test), the new page was missing from the site navigation, and one new test was flaky because two clones reassigned a bead within the same second.
- I then ran the recipe's stages again on the final tree in parallel parts, so there is no single green check run to look up. Every gate passed. Of the 531 selected test files, one test failed: the one sase-1ui tracks, which fails the same way on the base source.

Not run: a real model working through a change. sase-23l.8 did that for the Claude hook only.

Known limit: a process that leaves the command's process group, such as one started with setsid, survives an interrupt unnoticed. It is documented and noted above.

## Dependencies

- **Depends on:** [sase-23l.10](sase-23l.10.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.8](sase-23l.8.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md) | [sase-23l.11](sase-23l.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`eccef81`](https://github.com/sase-org/sase/commit/eccef815c9c5eddedb07c84b799b0a612ba8e76d) | fix(bead): find the agent a person interrupts, and prove the whole flow | [sase-23l.11](sase-23l.11.md) | 2026-12-23 10:49:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--5][1] | See what the author of the failing e2e tests recorded | 1 |
| read-by | [agent:sase-23l.11][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-23l.6][3] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][4] | Sibling phase status for the hook phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md

<!-- sase:referenced-by:end -->
