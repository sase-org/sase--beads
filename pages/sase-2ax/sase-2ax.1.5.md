# Bead: sase-2ax.1.5 — sase standing log

[Bead Pages](../README.md) / [sase-2ax.1](sase-2ax.1.md) / sase-2ax.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ax.plan.md) · **Assignee:** `sase-2ax.1.5` · **Size:** medium
**Created:** 2027-01-01 15:06:20 EST · **Closed:** 2027-01-02 00:06:07 EST
**Plan:** [202701/standing\_run\_log.md](https://github.com/sase-org/sase--plans/blob/main/202701/standing_run_log.md)

## Description

cli: add sase standing log in text and JSON, shorten sase standing, and show an AGENTS section on every run.

## Notes

[2027-01-02T05:05:52Z · sase-2ax.1.5] API for the next phases:
- sase.axe.standing_log is the one adapter. standing_log(sources, mode) returns the answer of the core; mode is task, all or summary. Get the sources from standing_inventory.standing_entries() with source_of(), or from source_of_task() for a bead that is loaded already. run_entry(source, run_id) returns one run. All of it blocks on disk. A look at the agents of an open run takes 0.25 s warm and up to 4 s cold.
- It has no page mode yet; pages can call bead_read_facade.standing_log with mode page and no host facts.
- Words, glyphs and colors: LOG_RUN_STATES, LOG_AGENT_STATES and the log_* labels in sase.bead.run_presentation, and STANDING_STATE_STYLES, which now has set_aside, in_review, checking and not_due.
- sase.bead.standing_log_text.standing_log_lines(log, width=...) returns rich Text lines that fit the width, so tui-log can reuse them.
- standing_rows.StandingRow has the facts for the list: results, needs_you, since, until, run_id.
- standing_state stays only for views that hold beads in memory: the TUI list (group_standing_runs) and the bulk page index (IssueDetailIndex). tui-section and pages should replace it and then delete it.
- The last check skips ticks that an open run or a guard held back. Job runs now record skip_reason (trigger or inhibited).
- tests/_standing_log_helpers.py has LogWorld: add_cases() records the 13 runs with agents and causes, check() records a check.

[2027-01-02T05:05:59Z · sase-2ax.1.5] PROPOSED FOLLOW-UP: tests/test_macro_directive_contract.py::test_runtime_directive_vocabulary_matches_core_contract fails on clean base 562d3bf565, too: the pinned sase-core 1a6921ff already has the %urgency directive and sase does not. Check whether the urgency epic that is under way fixes it.

[2027-01-02T05:06:07Z · sase-2ax.1.5] sase standing log works in text and JSON, sase standing has one line per task with what needs you first, and every run shows AGENTS with causes in sase bead show and read. Verified: 42 new tests cover the 13 cases, widths 80 and 110, and every state; on athena's real stores sase-29k shows the plan's results and causes. bob-cli-1b5 still says 'Missed twice' there, because the scheduler had not filled in its agents yet. Full check (run 6084bd5dabfa2753ee1f7548736c6764): all lint stages passed, 76492 tests passed, 1 failed; that one (%urgency directive contract) fails the same on the clean base. The standing screenshots are unchanged.

## Dependencies

- **Depends on:** [sase-2ax.1.3](sase-2ax.1.3.md) ✓ · ⧖ 2027-01-01
- **Depends on:** [sase-2ax.1.4](sase-2ax.1.4.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.6](sase-2ax.1.6.md) ◐ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.8](sase-2ax.1.8.md) ◐ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2ax.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.5/README.md) | [sase-2ax.1.5](sase-2ax.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3a65632`](https://github.com/sase-org/sase/commit/3a656327ee5fe15a3c7c0ab5773a2a2c1aa8b4f4) | feat(standing): add a log of every standing task's runs | [sase-2ax.1.5](sase-2ax.1.5.md) | 2027-01-02 00:08:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2ax.1.4][1] | consumer of my API; see why in progress | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.4/README.md

<!-- sase:referenced-by:end -->
