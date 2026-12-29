# Bead: sase-26s.1 — Cut SASE's idle CPU use on the MacBook

[Bead Pages](../README.md) / [sase-26s](README.md) / sase-26s.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26s.plan.md) · **Assignee:** `sase-26s.1.land`
**Created:** 2026-12-28 15:53:17 EST · **Closed:** 2026-12-29 09:24:14 EST
**Plan:** [202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_cpu_diet.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md

<!-- sase:links:end -->

## Description

SASE uses 60% of one core or less on the idle MacBook, down from about 90%, and every SASE feature that works there today still works.

## Notes

[2026-12-29T14:24:14Z · sase-26s.1.land] Landed. The 60% goal was MISSED: idle SASE on the Mac uses 71.80% of a core, down from 99.39%. Job starts fell from 31.60 to 19.66 a minute (target 25 met). Memory went from 1970 to 2005 MiB. The plan allowed for a miss: record the real number and turn off nothing more.

VERIFIED: read all 7 phases, their notes and the commits (sase 3ac0a510de, 4689e11939, 14c543784c, f442d7d8fd, 721310ed64, 47a8852e9b; sase-core f8ea145f, 5fecd133; chezmoi f51c2219) against the plan. All four reviewer decisions were followed. There are no NO COMMIT notes and no epic symbols. 283 targeted tests pass (5 more run only on macOS). sase-core CI is green on e83db1f5. On the Mac today: caches at schema 4, one Telegram receiver.

INTEGRATED: reviewed all 17 later commits that are not this epic's; no change was needed. The reboot line only stats three paths when idle. The capacity publisher costs about 40 ms every 15 s on athena. The hijack latch change (ad8f0cb657) narrows what the cleanup job acts on, so process_exit still watches all of it. The procs split kept named_proc_needs_reconciliation. Master Gate is red for other reasons: the TUI import budget (sase-26h.1.6 has the fix) and release_cut temp directories (sase-275).

FOLLOW-UPS, new: sase-276 (1.6 note 1), sase-277 (1.7 note 4), sase-279 (1.7 note 5, idle cost), sase-27a (1.7 notes 5 and 9: all jobs on the Mac time out together, so one bead), sase-27b (1.7 note 6), sase-27c (1.7 note 7), sase-27d (1.7 note 8).
Already tracked, +1 added: sase-20b (1.1 note 2, 1.4 note 2), sase-270 (1.4 note 3), sase-25v and sase-1ry (1.5 note 1). Also +1 on sase-1vp for slow link writes seen while landing.
Not filed: test_configured.py failures (1.2 note 1, 1.4 note 4) are on active epic sase-260.1 as notes 1 and 2; all 8 pass here with sase-github 0.2.25. The two other macOS ps callers (1.2 note 2) were only worth doing if the idle TUI still started ps, and it does not.

Only Bryan can try: a mac Bob task, an Obsidian gate, a Telegram reply.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) | [sase-26s.1](sase-26s.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase--plans | [`sase--plans@0111033`](https://github.com/sase-org/sase--plans/commit/01110334e61807525ae645b026307c1374e905e7) | chore(plans): mark the MacBook CPU plan done | [sase-26s.1](sase-26s.1.md) | 2026-12-29 09:26:31 EST |
