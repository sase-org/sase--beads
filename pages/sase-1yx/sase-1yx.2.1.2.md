# Bead: sase-1yx.2.1.2 — Reboot-lost monitors notify, and pure sleep monitors re-arm

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.2` · **Size:** medium
**Created:** 2026-12-15 16:01:35 EST · **Closed:** 2026-12-16 08:25:18 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

lost-monitors: every monitor lost to a reboot posts one notice naming its recovery; a pure `sleep <duration>` monitor settles completed at its original deadline and launches its follow-up once.

## Notes

[2026-12-16T13:25:18Z · sase-1yx.2.1.2] lost-monitors done: pure sleep past deadline settles completed with reboot termination and launches follow-up once; before deadline waits; non-sleep stays lost with one monitor notice deduped on monitor id. Verified: 5 targeted pytest pass (test_monitor_reboot_lost + updated pre-reboot notice test); sase tool run check lint gates green (fmt, ruff, mypy, symvision, docs); full check test lane still running as run 145aee195ecedfe65ec399cc1d682140 when turn ended.

## Dependencies

- **Depends on:** [sase-1yx.2.1.1](sase-1yx.2.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md) | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9e7f0e4`](https://github.com/sase-org/sase/commit/9e7f0e43051d5b8e04fc088f0f87750e65650c68) | feat(monitor): notify reboot-lost monitors and re-arm pure sleep waits | [sase-1yx.2.1.2](sase-1yx.2.1.2.md) | 2026-12-16 08:27:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.2][2] | Need phase scope and design file | 3 |
| read-by | [agent:sase-1yx.2.1.5][3] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->
