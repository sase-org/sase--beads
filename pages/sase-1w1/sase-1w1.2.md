# Bead: sase-1w1.2 — Give axe error digests standing-cause memory

[Bead Pages](../README.md) / [sase-1w1](README.md) / sase-1w1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1i2.md) · **Assignee:** `sase-1w1.2` · **Size:** medium
**Created:** 2026-11-29 14:32:02 EST · **Closed:** 2026-11-29 16:23:52 EST
**Plan:** [202611/athena\_notification\_storm\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/athena_notification_storm_fixes.md)

## Description

digest_standing: a sase-core decider tracks each (routine, job, signature) cause across digest intervals; only new causes open a priority row, a cause that keeps failing only +1s its row, and dismissal is honored.

## Notes

[2026-11-29T21:23:52Z · sase-1w1.2] digest_standing landed and verified. Core: new pure decider decide_axe_error_digest_standing (sase-core axe_error/standing.rs + Wire types, open when any cause is new else repeat, 3h quiet gap, reannounce_after=86400 per digest_reminder=daily, instant timestamp comparison, mixed-offset safe) with PyO3 binding and 7 core + 2 binding tests. Python: standing memory at ~/.sase/axe/error_digest_standing.json (load/save under error lock), notify_axe_error_digest writes the digest file every interval then routes through the decider — open creates a row noting new-cause count, repeat +1s the most-recently-announced standing row with a still-failing note (silent on dismissed rows, never resurfaces), corrupt state/decider errors fall back to today's create path. 6 new tests in tests/test_axe_error_digest_standing.py (13 intervals->1 row+12 +1s, dismissal honored, mixed new+standing opens 1 row, corrupt-state fallback, truthful chop counts). Docs: notification-types.md axe row and scheduler-housekeeping.md error_digest paragraph (scheduler.md has no digest-behavior text to update; notifications.md Errors-tab row unchanged). Verified: sase-core sase tool run check PASS (7e116006), sase sase tool run check PASS incl. escalated full suite (b16b5cd5). Before-number (read-only, 2026-11-29): 2 axe-error-digest rows for 2026-11-29. Re-measure after install: sase notify list -j --all | count sender==axe rows per day — expect <=1 digest row/day for an unchanged cause. Note: sase-core side is uncommitted in the linked checkout; host commit flow must commit it first and move sase-core-revision.txt past it before this runs from an installed sase.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.2/README.md) | [sase-1w1.2](sase-1w1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@bee95f8`](https://github.com/sase-org/sase-core/commit/bee95f815b316faa215c4ea265d1a63b3e4bc1c7) | feat(axe-error): add pure decide\_axe\_error\_digest\_standing decider | [sase-1w1.2](sase-1w1.2.md) | 2026-11-29 16:24:57 EST |
| sase | [`c579bd3`](https://github.com/sase-org/sase/commit/c579bd3c570e2a411def82dd268160a530c843cf) | feat(axe): route error digest notifications through standing memory | [sase-1w1.2](sase-1w1.2.md) | 2026-11-29 17:32:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1w1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->
