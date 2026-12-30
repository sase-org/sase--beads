# Bead: sase-252.1.8 — The sase reboot command

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.8` · **Size:** large
**Created:** 2026-12-26 11:37:12 EST · **Closed:** 2026-12-28 23:42:28 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

reboot: add the preview, confirmation, password-first step, commit wait, pausing, cancel and rollback, and finally the real reboot.

## Notes

[2026-12-29T04:43:20Z · sase-252.1.8.1.land--code] Verified Phase reboot of plan:202612/seamless_reboots.md is complete via closed child epic sase-252.1.8.1 (plan:202612/planned_reboot.md, status: done) plus the two final landing fixes from plan:202612/reboot_waits_for_host_work.md: shared reboot engine with typed steps for CLI/TUI, read-only grouped preview (sase reboot -n) and confirmation (sase reboot, -y, -w), password-first fixed sudo helper waiting on pipe for exact go message (and sudo -n without TTY), bounded host launch hold, 3-minute wait for finishing work including host commits/handoffs and settling monitors committing or launching follow-ups, parallel pause + rescan, up to 30-second exit wait for finished runners before ordering, durable record flush before go, Esc/Ctrl-C/helper-loss/abandoned-owner rollback, pre-change refusals (inside SASE agent/monitor, macOS, service-host readiness), completion/docs (docs/reference/automation/reboot-recovery.md), and real-process fakey E2E coverage. Verified: just fix clean; sase tool run check (07c2474026f0a68a1ffcd408997dc44a) passed all 21 non-test stages and 72,957 scoped tests (the 43 failures were all ambient GIT_EDITOR=false rebase-continue failures under sase-200 and passed 43/43 with GIT_EDITOR=true); 728/728 reboot unit/chop tests, 36/36 fakey reboot E2E tests (35/36 default env + shutdown with GIT_EDITOR=true), and 2/2 TUI bead-note E2E tests passed. Epic-symbols lists for sase-252.1.8.1 and sase-252.1.8 are empty; sase-252.1 and sase-252 remain open.

## Dependencies

- **Blocks:** [sase-252.1.10](sase-252.1.10.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.6](sase-252.1.6.md) ✓ · ⧖ 2026-12-26
- **Depends on:** [sase-252.1.7](sase-252.1.7.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [sase-252.1.9](sase-252.1.9.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) | [sase-252.1.8](sase-252.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | Size up the reboot phases for the release question | 1 |
| read-by | [agent:sase-252.1.10][2] | See what the reboot command phase left for the VM proof | 1 |
| read-by | [agent:sase-252.1.8.1.land--code][3] | Confirm auto-closed status | 3 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.10/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md

<!-- sase:referenced-by:end -->
