# Bead: sase-21z.8 — Add a content-only change cursor to the agent artifact index (sase-core)

[Bead Pages](../README.md) / [sase-21z](README.md) / sase-21z.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7g.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7g.plan.md) · **Assignee:** `sase-21z.8` · **Size:** medium
**Created:** 2026-12-21 08:52:09 EST · **Closed:** 2026-12-21 09:40:38 EST
**Plan:** [202612/agents\_tab\_auto\_refresh.md](https://github.com/sase-org/sase--plans/blob/main/202612/agents_tab_auto_refresh.md)

## Description

core-cursor: in the linked sase-core repo, add change_seq, tombstones, a monotonic head, and an index_epoch to the agent artifact index (bumped only on content changes, in the writer's transaction), plus a read-only changes_since binding.

## Notes

[2026-12-21T14:40:09Z · sase-21z.8] PROPOSED FOLLOW-UP: Stabilize telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting under full-check host load; existing flake task sase-1wg tracks the 100 ms GIL-wait assertion. This run failed at 101.14 ms in full just check and passed on immediate isolated rerun.

[2026-12-21T14:40:38Z · sase-21z.8] Verified core cursor tests and PyO3 binding round-trip. Full check passed format, features, and clippy, then failed only on known sase-1wg GIL-wait timing flake (101.14 ms vs 100 ms); isolated rerun passed. Epic-symbols empty.

## Dependencies

- **Blocks:** [sase-21z.9](sase-21z.9.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21z.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.8/README.md) | [sase-21z.8](sase-21z.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e6fec6a`](https://github.com/sase-org/sase-core/commit/e6fec6aff86de055e8408649b96514c365e6a3d7) | feat(agent-scan): add content change cursor to artifact index | [sase-21z.8](sase-21z.8.md) | 2026-12-21 09:41:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21z.8][1] | Need the phase scope, design file, decisions, and prior notes before doing work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.8/README.md

<!-- sase:referenced-by:end -->
