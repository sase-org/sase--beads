# Bead: sase-1w1.3 — Settle publication standing alerts on clear and stop double-announcing them

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.3` · **Size:** medium
**Created:** 2026-11-29 14:32:02 EST · **Closed:** 2026-11-29 19:34:04 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

pub_alerts: a cleared publication standing alert is dismissed, an alert opens only after a short grace instead of on the first attempt, and standing transitions stop counting as agent_publication errors.

## Notes

[2026-11-29T19:58:34Z · sase-1w1.3] BEFORE: The Nov. 27–28 review found 3 first-attempt publication races (lock_busy/charged_item_error) that cleared within 10 minutes; one charged_item_error row cleared in 7 minutes but remained undismissed for 22 hours. AFTER INSTALL: Run `sase notify list -j --all` on athena; confirm sub-grace failures create no standing row and cleared publication rows are dismissed.

[2026-11-29T19:58:49Z · sase-1w1.3] BEFORE: The Nov. 27–28 review found 3 first-attempt publication races (lock_busy/charged_item_error) that cleared within 10 minutes; one charged_item_error row cleared in 7 minutes but remained undismissed for 22 hours. AFTER INSTALL: Run `sase notify list -j --all` on athena; confirm sub-grace failures create no standing row and cleared publication rows are dismissed.

[2026-11-29T22:23:51Z · sase-1w1.3--1] PROPOSED FOLLOW-UP: Corroborate existing sase-1vv timing flake — core full check measured identical_revalidate_is_cheaper_than_cold_decode at 528ms warm versus 202ms cold under load; isolated rerun passed in 0.35s.

[2026-11-30T00:32:30Z · sase-1w1.3--2] AFTER INSTALL (2026-11-29): On athena, `sase notify list -j --all` returned no rows from the agent-publication sender or with agent-publication-standing: dedup keys, including dismissed rows. No current host row was available to inspect for a clear transition; regression tests cover the 7-minute self-healing case and clear/dismiss behavior. The 42 focused publication tests, linked core check, and final primary check passed.

[2026-11-30T00:34:04Z · sase-1w1.3--2] Verified: linked sase-core check passed; focused publication tests passed 42/42; primary sase tool check passed. Athena notification listing showed no agent-publication standing rows, including dismissed rows, so no live host row was available to inspect for a clear transition; regression tests cover the 7-minute self-healing no-row case and clear/dismiss behavior. epic-symbols reported no entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.3.md) | [sase-1w1.3](sase-1w1.3.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b0aadc0`](https://github.com/sase-org/sase-core/commit/b0aadc06393e88a7ece134949921e92ce51ffde2) | feat(publication)!: add standing alert opening grace | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 15:04:09 EST |
| sase | [`e53e844`](https://github.com/sase-org/sase/commit/e53e8443c597118603e98fcc76996b67fbec85b3) | fix(publication): settle cleared standing alerts | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 15:06:52 EST |
| sase-core | [`sase-core@1c6ba90`](https://github.com/sase-org/sase-core/commit/1c6ba90361290b42ff80feed19e772c6db52c672) | test(publication): use current recovery schema fixtures | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 17:39:24 EST |
| sase | [`3d2ea76`](https://github.com/sase-org/sase/commit/3d2ea76228c342df6d3a8c05fc85d9010098776c) | fix(publication): honor grace period in pending alert counts | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 17:41:09 EST |
| sase | [`514a3f6`](https://github.com/sase-org/sase/commit/514a3f69629e86acb9384825fbafa350135050b3) | test(agents\_sync): align publication tests with retry grace | [sase-1w1.3](sase-1w1.3.md) | 2026-11-29 19:37:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.3--1][1] | Need phase scope, recorded work, and design before verifying completion | 1 |
| read-by | [agent:sase-1w1.3--2][1] | Inspect the newly recorded post-install verification note before phase close | 5 |
| read-by | [agent:sase-1w1.4][2] | Need closed publication-standing phase scope before routing the NEW test as an epic-caused discovered issue | 1 |
| read-by | [agent:sase-1w1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.4.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
