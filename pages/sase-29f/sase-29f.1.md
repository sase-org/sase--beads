# Bead: sase-29f.1 — Make \`,x\` relaunches fast without rereading the whole agent archive

[Bead Pages](../README.md) / [sase-29f](README.md) / sase-29f.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.land`
**Created:** 2026-12-30 20:23:33 EST · **Closed:** 2026-12-31 22:25:26 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fast_relaunch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md

<!-- sase:links:end -->

## Description

On athena, a `,x` cleanup finishes in under 10 s (today 59 to 199 s). The relaunch after it starts in under 30 s alone and under 60 s with four at once (today 188 to 1127 s). Every rule that protects names, running agents and unfinished work stays as it is.

## Notes

[2026-12-31T23:00:56Z · sase-29f.1.land] LANDING AUDIT: NOT READY TO CLOSE. All six phases, their notes, the source and the commits were checked (sase f6d73807d8, 9da5c0c0bb, dcfe340eaf, 8897c5522b; sase-core 29f37b46 and b486a813, both inside the current pin). The work is there and the safety rules hold; the relaunch barrier is unchanged. No NO COMMIT notes and no epic symbols. REMAINING: real cleanups of finished agents still take 12 to 430 s, all of it in side_effects, because delete_agent_artifacts builds a wait dependency index of the whole project for every deleted agent (6.4 to 6.8 s each for sase). The benchmark missed it because its targets live in a nearly empty project. A tale plan, fast_relaunch_landing, fixes this and then closes this epic. FOLLOW-UPS: (1) sase-29f.1.3 note 1, unused validate_queue_capacity: resolved upstream, the symbol is private now. (2) sase-29f.1.3 note 2, index gc without the guard: in the tale. (3) sase-29f.1.4 note 1, group save and the cleanup fallback: in the tale. (4) sase-29f.1.5 note 2, outdated audit comment: in the tale. (5) sase-29f.1.6 note 1, stat the name sources on threads, and (6) note 3, names validated twice per launch: both recorded on sase-wy, which tracks what is left of the name lock convoy and stays open. (7) sase-29f.1.6 note 2, the first cleanup without a verified projection checks every bundle: declined. It happens once per machine, the epic plan chose the full sync for that case on purpose, and athena already has its verified start. The tale removes the one command that kept dropping it. (8) sase-29f.1.6 note 4, reboot test flake: +1 on sase-270, same git config lock error. Also: sase-1vs already reported the slow cleanups, and got a +1 with the cause.

[2027-01-01T03:25:26Z · sase-29f.1.land--code] All six phases were checked against the source by the landing audit (note 1), and the landing plan fast_relaunch_landing is implemented. Note 1 holds the outcome of every follow-up.
CHANGED: (1) a cleanup builds the wait dependency index only for a waiter that needs it, once per deletion. (2) The group save, the cleanup fallback and the bulk kill publish use the small dismissal update. (3) sase agent index gc uses the guarded full sync, so a kill or wipe during it survives and the next cleanup needs no full sync; it exits 1 and says why when the sync fails. The unguarded Python replace wrapper is gone. (4) The benchmark puts its targets into the largest copied project.
MEASURED on a copy of athena, 20,000 runs in the project, before -> now: one finished agent, cleanup 12.8 -> 5.3 to 5.7 s, launch 22 to 24 s. One session, 11.4 -> 5.1 to 5.7 s, launch 25 to 30 s. Four finished agents, 18.1 -> 5.4 to 7.5 s, launch 34 to 51 s. Four sessions, 25.3 -> 6.6 to 12.2 s, launch 42 to 77 s.
MISSED: four sessions at once were over 10 s in two of four rounds (12.2 and 11.0 s) and over 60 s to launch in one (77 s), on a busy host and always as the last batch. Run first they took 7.6 and 6.6 s. No cost specific to sessions was found.
NOT AS PLANNED: refused_programs is not 0 in a copy. It is 27 per cleanup and 44 per launch: git remote lookups in the real checkouts, and a systemd-run probe, all refused. An strace of one relaunch showed no write outside the copy except temp files that it removed itself.
CHECK: sase tool run check (31b1f565701ae03f2a1a688bf72ad8c5) passed every lint stage and exits 1 on four tests. None comes from this work: sase-2ag (two tests, only with SASE_PLAN set), sase-2ah, and the GC flake sase-20p. sase-29j, the import budget, was red before and is now 455 bytes smaller.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.1.land.md) | [sase-29f.1](sase-29f.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8d18d79`](https://github.com/sase-org/sase/commit/8d18d79d2050f22bca69f74e20647964c8c567e5) | perf(agents): stop cleanups from indexing a whole project per deleted agent | [sase-29f.1](sase-29f.1.md) | 2026-12-31 22:28:59 EST |
| sase--plans | [`sase--plans@6812a7d`](https://github.com/sase-org/sase--plans/commit/6812a7da3ea3b13a3e9f8c1a3d2c7b13acbd4c3f) | docs(plans): mark the fast relaunch epic as done | [sase-29f.1](sase-29f.1.md) | 2026-12-31 22:30:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.3][1] | Need decisions and published core interfaces for the bridge phase | 1 |
| read-by | [agent:sase-29f.1.4][2] | Need epic decisions and sibling phase notes | 1 |
| read-by | [agent:sase-29f.1.5][3] | Need epic decisions and notes | 1 |
| read-by | [agent:sase-29f.1.6][4] | epic decisions and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.6/README.md

<!-- sase:referenced-by:end -->
