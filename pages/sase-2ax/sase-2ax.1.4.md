# Bead: sase-2ax.1.4 — One log function in sase-core

[Bead Pages](../README.md) / [sase-2ax.1](sase-2ax.1.md) / sase-2ax.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ax.plan.md) · **Assignee:** `sase-2ax.1.4` · **Size:** medium
**Created:** 2027-01-01 15:06:20 EST · **Closed:** 2027-01-01 17:47:25 EST
**Plan:** [202701/standing\_run\_log.md](https://github.com/sase-org/sase--plans/blob/main/202701/standing_run_log.md)

## Description

core-log: add standing_log, which returns each task's state and what needs a person, plus runs, pauses and set-asides grouped by recency, with counts and a cursor.

## Notes

[2027-01-01T22:47:15Z · sase-2ax.1.4] API for the next phases. Binding: bead_standing_log(request); types are in sase-core bead/standing_log/wire.rs.
- mode: task (one source, pages with before/cursor), all (now, unsolved, today, yesterday), summary (states only, for lists), page (UTC, newest 20 runs then months; ignores clock, zone and host facts). limit counts ended runs: default 40, page 20.
- last_check.answer has a fifth value, error, for a check that broke. unknown means undecided and is no error. Pass raw items; for a job that names none, pass the project key. The answer shows project names.
- not_due is no state of its own: the task is open, and checked.answer says not_due.
- open_run takes phase (waiting, running, checking, in_review), live agents, waits_for, question and notice_at. The host owns the 6 hour and 2 day rules; the core only compares notice_at with now.
- Without host facts, an open run counts as running. A reviewed bead is in_review once its assignee has a contribution.
- A reviewed bead that closed as done without a stored verdict is checking while it is the newest run, else unjudged. bob-cli-1bs and bob-cli-1bj read that way until causes copies their verdicts.
- Cause sentences live in the core (bead/standing_log/cause.rs), so show cause.text. Known kinds: the plan's five, plus failed_before_reply ("The agent failed before it replied"). Any other kind still shows its detail.
- A failed older run appears under unsolved on the first page and again in its place on later pages.
- Periods group runs by start day. left_out counts runs that are neither listed there nor under unsolved.

Measured: 5,000 runs, warm, 20 calls each, on athena under load: median 151-184 ms, worst 276 ms (limit 300 ms). Built with the dev-update profile, which is release without LTO. The first call, which builds the read model, took 2.4 s. Repeat with: cargo run --release --example bench_standing_log

[2027-01-01T22:47:25Z · sase-2ax.1.4] Added standing_log and its binding bead_standing_log in sase-core. sase tool run check passed there (run b0fe69bb23669bbe869cb11b701ce207). Tests cover the 13 cases, a quarterly job, midnight, both clock changes, a machine without a check, and paging without a gap or repeat. On the real stores, sase-29k shows the plan's periods and counts. 5,000 runs: worst 276 ms of 300 ms, in an optimized build without LTO.

## Dependencies

- **Depends on:** [sase-2ax.1.1](sase-2ax.1.1.md) ✓ · ⧖ 2027-01-01
- **Blocks:** [sase-2ax.1.5](sase-2ax.1.5.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-2ax.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.4/README.md) | [sase-2ax.1.4](sase-2ax.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6fed72d`](https://github.com/sase-org/sase-core/commit/6fed72dd1fe5be30e916af211a685669d1783788) | feat(bead): add one log of a standing task's runs | [sase-2ax.1.4](sase-2ax.1.4.md) | 2027-01-01 17:48:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-2ax.1.3][1] | API notes of the log function | 1 |
| read-by | [agent:sase-2ax.1.4][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.1.4/README.md

<!-- sase:referenced-by:end -->
