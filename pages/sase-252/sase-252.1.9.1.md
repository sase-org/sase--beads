# Bead: sase-252.1.9.1 — Reboot from the TUI

[Bead Pages](../README.md) / [sase-252.1.9](sase-252.1.9.md) / sase-252.1.9.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.9](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.9.md) · **Assignee:** `sase-252.1.9.1.land`
**Created:** 2026-12-28 23:53:00 EST
**Plan:** [202612/tui\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/tui_reboot.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/tui_reboot.md

<!-- sase:links:end -->

## Description

From the TUI, a person can preview, start and cancel a careful reboot of this machine. After any restart they can see on the Agents tab what came back, and continue every paused agent with one key.

## Notes

[2026-12-29T07:41:40Z · sase-26h.1.5--6] DISCOVERED ISSUE: 4456040133 (reboot recovery line) made master red. event_refresh/_reboot.py and reboot/summary.py imported sase.reboot.store at module level, which loads sase.core.atomic_temp and sase.notification_gates.durability at TUI startup; tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails (Master Gate run 52463494358, also on clean bbffb521de). The fix, function-level imports in both files, lands with the sase commit of sase-26h.1.5. Later phases: keep imports of the store inside functions in anything the TUI loads at startup.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.9.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.9.1.land/README.md) | [sase-252.1.9.1](sase-252.1.9.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.4][1] | Confirm the import-budget failure is recorded there | 1 |
| read-by | [agent:sase-26s.1.land][2] | Landing sase-26s.1: is the red TUI import budget or the test_configured failure already recorded here | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->
