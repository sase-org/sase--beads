# Bead: sase-252.1.8.1 — Make sase reboot safe to start and safe to cancel

[Bead Pages](../README.md) / [sase-252.1.8](sase-252.1.8.md) / sase-252.1.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.land`
**Created:** 2026-12-28 07:58:07 EST · **Closed:** 2026-12-28 23:42:28 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/planned_reboot.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md

<!-- sase:links:end -->

## Description

Let a person preview and restart this Linux machine while preserving working agents, including when the command dies or the reboot fails.

## Notes

[2026-12-29T02:49:49Z · sase-252.1.8.1.land] LANDING CHECK on f57d80f1ab: the epic is complete except for two gaps, which a tale plan (Let a reboot wait until SASE has finished its own work) fixes before it closes this bead.

Gaps, both in the wait for finishing work:
1. While a watched check that passed makes its host commit, the reboot is refused with "Cannot match a watched command to its turn", or an operation under way rolls back. It should wait. Reproduced with the preview fixtures.
2. The order can go out while the runner of a finished turn is still closing down (0.1 to 0.4 s against 0.65 s, in 3 of 3 runs), so its completion notice can be lost. This settles note 2 of sase-252.1.8.1.7.

Checked: all seven phases, their notes and commits, and the code against the plan. The core pin f8ea145f contains both core commits (b93cd578, fdbdf13c). No phase has a NO COMMIT note. No epic symbols are left for this bead or sase-252.1.8, and Symvision passes. 806 tests passed: 771 reboot, CLI, job, facade and completion tests and 35 end-to-end tests. No sudo, no reboot, no real agent paused.

The Master Gate on f57d80f1ab has three failed tests so far, each passing 3 of 3 times locally: test_the_launcher_dies[created] (sase-252.1 note 3), test_rows_apply_and_loading_clears_while_cleanup_is_blocked (sase-129) and test_diff_badge_worker_does_not_block_loop_pump (sase-272). Two shards were still running.

Integration: reviewed 14c543784c, 4689e11939, 3ac0a510de, ca13106c9f, cfed2bef47, 8f4f31bc99, 0cd16d701d, 9bbfdd4b73, e91a205b19 and d8dad2f996. None needs a change for this epic. The Linux service unit that the readiness check compares is unchanged.

[2026-12-29T02:49:56Z · sase-252.1.8.1.land] FOLLOW-UP TRIAGE for all PROPOSED FOLLOW-UP notes:
- Busy .git/config lock when two agents launch at once (.3 #3, .4 #3, .5 #1, .7 #1): new bug sase-270. The shared retry does not recognize the message of git config.
- Conflict during a prepared completion (.6 #3): new bug sase-271.
- GIT_EDITOR=false breaks rebase --continue (.6 #1): +1 on sase-200.
- Symvision needs the sase-bob checkout (.2 #3): +1 on sase-20b.
- test_configured.py needs a newer sase-github (.2 #4, .3 #1 and #3): added to sase-260.1.
- Damaged SQLite file in the simulated boot (.2 #2): noted on sase-252.1 with a likely cause. The helper is older than this epic.
- No notice when the job calls off an abandoned reboot (.4 #1): noted on sase-252.1. The plan does not ask for one.
- Cancel at the real sudo prompt (.5 #2): noted on sase-252.1.10, the virtual machine phase.
- Finished runner at the reboot (.7 #2): part of the tale plan above.
- Declined: type annotations in tests (.1 #1, .2 #1). The mypy gate checks src only.

[2026-12-29T04:42:28Z · sase-252.1.8.1.land--code] Implemented both remaining landing fixes from plan:202612/reboot_waits_for_host_work.md (settling on Landing Notes #1 and #2 on sase-252.1.8.1): (1) settling monitors whose command reached a non-lost terminal state without stopped_at/done.json are kept in live reboot inventory (using monitor_supervisor_identity), matched against active monitor procs, and described as finalizing agents so sase reboot waits up to 3 minutes instead of refusing, while post-boot recovery still leaves an abandoned settling monitor as needs_you without restarting it; (2) Watch tracks working/finishing runner processes by (pid, process_identity) and delays a core-approved ready_to_order by up to 30 seconds while an exited turn's runner is still alive (with Stage.WAITING progress, normal cancel/helper-loss/hold checks, and no prompt on timeout). Updated docs/reference/automation/reboot-recovery.md and added unit + fakey E2E coverage. Verified: just fix clean; sase tool run check (07c2474026f0a68a1ffcd408997dc44a) passed all 21 fmt/lint/docs/validation/symvision stages and 72,957 scoped tests (the 43 failures were all ambient GIT_EDITOR=false rebase-continue failures under sase-200 and passed 43/43 when re-run with GIT_EDITOR=true); targeted suites passed: 728/728 in tests/test_reboot_*.py + tests/test_axe_chop_reboot_recovery.py, 36/36 in tests/fakey/test_reboot_*.py (35/36 default env + shutdown case with GIT_EDITOR=true), and 2/2 in tests/ace/tui/test_agents_bead_note_e2e.py. Epic-symbols lists for sase-252.1.8.1 and sase-252.1.8 are empty. No sudo, reboot, or real agent pause was run.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.land.md) | [sase-252.1.8.1](sase-252.1.8.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`81c9918`](https://github.com/sase-org/sase/commit/81c991868a17f2efcddc31a783ed20230a834e25) | fix(reboot): wait for settling monitors and exiting runners before ordering | [sase-252.1.8.1](sase-252.1.8.1.md) | 2026-12-28 23:46:15 EST |
| sase--plans | [`sase--plans@95e3067`](https://github.com/sase-org/sase--plans/commit/95e3067eed4bc2895cfbd11d676e88e5517c9048) | chore(plans): mark planned\_reboot epic plan done | [sase-252.1.8.1](sase-252.1.8.1.md) | 2026-12-28 23:48:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.4][1] | Epic decisions | 1 |
| read-by | [agent:sase-252.1.8.1.5][2] | epic decisions and notes | 1 |
| read-by | [agent:sase-252.1.8.1.7][3] | Epic decisions | 1 |
| read-by | [agent:sase-252.1.8.1.land--code][4] | Verify notes and exact state before closing | 2 |
| read-by | [agent:sase-252.1.land][5] | Need nested epic close notes for landing sase-252.1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
