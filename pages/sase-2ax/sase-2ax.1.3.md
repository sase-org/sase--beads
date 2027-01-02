# Bead: sase-2ax.1.3 — Say why a run was not fixed

[Bead Pages](../README.md) / [sase-2ax.1](sase-2ax.1.md) / sase-2ax.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ax.plan.md) · **Assignee:** `sase-2ax.1.3` · **Size:** medium
**Created:** 2027-01-01 15:06:20 EST · **Closed:** 2027-01-01 21:07:20 EST
**Plan:** [202701/standing\_run\_log.md](https://github.com/sase-org/sase--plans/blob/main/202701/standing_run_log.md)

## Description

causes: name the cause of every ending that is not done, give a crash before the first reply a free retry, publish reviewed verdicts, and fill in the runs that exist already.

## Notes

[2027-01-02T02:06:49Z · sase-2ax.1.3] API for the next phases:
- BeadContribution.cause (kind, text) is filled for every ending that is not done. Kinds: crashed_before_reply, failed_before_reply, never_started, stopped, vanished, failed. They are chosen in sase.axe.standing_causes; the sentences stay in sase-core.
- sase.axe.standing_reviewed.stored_verdict(bead) returns the verdict that a reviewed bead has itself, in the fields of a settled run. Decisions read it first, then the local file.
- sase.axe.standing_backfill.fill_in_finished_runs runs on every tick of a job with a standing key, at most once an hour, and looks at each finished run of the last 14 days once. Its memory is standing_backfill.json in the state directory of the job.
- tests/_standing_run_cases.py has the 13 cases (RUN_CASES) and RunHistory, which records them in a test store. Use them in cli, tui-log and pages.
- followers.to_wire() does not have the cause yet; the cli phase shows it under AGENTS.
- sase-core-revision.txt is at 63aa51d0. cli needs 6fed72dd or later for bead_standing_log.

[2027-01-02T02:07:01Z · sase-2ax.1.3] PROPOSED FOLLOW-UP: sase-bob tests/test_contributions.py::test_a_research_lead_that_cites_only_an_id_still_names_the_folder fails in the sase venv with an IndexError in tests/test_harvest.py, also against unchanged sase b941cbebc3; find out whether that is only this venv.

[2027-01-02T02:07:09Z · sase-2ax.1.3] PROPOSED FOLLOW-UP: Tests start real detached workers (python -m sase.bead.contributions store-1 --run) that outlive their test by up to 120 s; dozens were alive during just check. Stub save_after_exit or its Popen in the shared test fixtures.

[2027-01-02T02:07:20Z · sase-2ax.1.3] Every ending that is not done is saved with its cause, a crash before the first reply counts as interrupted (fixes sase-2b0), reviewed verdicts are stored on their beads, and older finished runs are filled in once. Verified: sase tool run check passed (run 1848923be48d5ac6e605fbecac509e49, exit 0); the 13 cases give 7 fixed, 2 without an agent, 1 fell short and 3 crashes; the same code on temporary copies of the real stores gave the right agents, causes and verdicts for all 13 runs, with full paths removed. Not yet run live: the scheduler fills in the real runs after sase update on athena, due by January 12.

## Dependencies

- **Depends on:** [sase-2ax.1.2](sase-2ax.1.2.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.5](sase-2ax.1.5.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2ax.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.3/README.md) | [sase-2ax.1.3](sase-2ax.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`562d3bf`](https://github.com/sase-org/sase/commit/562d3bf5658ad41dd41bbda25109667ae45a7476) | feat(axe): say why a standing run was not fixed | [sase-2ax.1.3](sase-2ax.1.3.md) | 2027-01-01 21:09:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2ax.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.3/README.md

<!-- sase:referenced-by:end -->
