# Bead: sase-27k.1 — Audited, visible reads of other projects' memory

[Bead Pages](../README.md) / [sase-27k](README.md) / sase-27k.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.land`
**Created:** 2026-12-29 13:13:44 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/cross_project_memory_reads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md

<!-- sase:links:end -->

## Description

An agent can read all of another project's memory, core notes included, with the `sase memory read -p` command it already knows. Each read is recorded once, under the agent that made it, and every SASE screen that shows memory reads says whose memory it was.

## Notes

[2026-12-30T09:24:21Z · sase-27r--code] DISCOVERED ISSUE: tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget exceeds the 11,366,949-byte cap after phase sase-27k.1.7. tools/tui_import_closure --diff measured 11,353,922 bytes at fc8b4aaf62, then 11,374,294 at 9c11c0fed0 (+20,372). Newly eager sase.memory.agents_view and agents_view_render account for 11,761 and 5,474 bytes. Consider deferring those imports until use. On 49e619cbe669 the check (run 9744f857cebae39c9825f94fd6775e38) measured 11,377,553 bytes with zero change from the Telegram work. CPU time was under budget.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.land/README.md) | [sase-27k.1](sase-27k.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.7][1] | Need parent epic overview and sibling phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.7/README.md

<!-- sase:referenced-by:end -->
