# Bead: sase-252.1 — Seamless reboots

[Bead Pages](../README.md) / [sase-252](README.md) / sase-252.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.land`
**Created:** 2026-12-26 11:37:09 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/seamless_reboots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md

<!-- sase:links:end -->

## Description

After any restart of a machine, SASE brings back the agents that were cut off without losing their work, and `sase reboot` (terminal or TUI) shows what will happen, pauses working agents safely, reboots, and continues them.

## Notes

[2026-12-28T09:27:33Z · sase-262.1.land] DISCOVERED ISSUE: tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown] failed once in the Master Gate on b8077c8fa2 (run 52252749201, job 161587903573) and passed on the next commit, 15a1e04f50. After the boot, a second sase bead work was refused: 'bead-work cleanup would become destructive after preview; rerun to review ...land' (bead/cli_work_cleanup_apply.py:144). It looks like an agent changed state between the preview and the cleanup. Found while landing sase-262.1, which does not touch this code. I did not reproduce it locally.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) | [sase-252.1](sase-252.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.sase-254.cld][1] | Relevant to running a gateway or updates on the MacBook | 1 |
| read-by | [agent:sase-23j.1.3--1][2] | Will this epic land on master during the 0.20.0 rehearsal? | 1 |
| read-by | [agent:sase-23j.1.3--2][2] | See which reboot phases are landing during the release window | 1 |
| read-by | [agent:sase-252.1.1][3] | Parent epic notes | 2 |
| read-by | [agent:sase-252.1.2][4] | Need epic context, other phases and boundaries | 2 |
| read-by | [agent:sase-252.1.3][5] | Need the epic state and sibling phases | 1 |
| read-by | [agent:sase-252.1.5.1.1][6] | Need ancestor epic decisions | 1 |
| read-by | [agent:sase-252.1.5.1.land][7] | Need the parent link | 1 |
| read-by | [agent:sase-252.1.6][8] | See the epic's phase layout and notes before working phase 6 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-254.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.3/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.1/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.6/README.md

<!-- sase:referenced-by:end -->
