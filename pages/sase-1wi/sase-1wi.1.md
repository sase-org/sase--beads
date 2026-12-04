# Bead: sase-1wi.1 — Keep the ToolRun store WAL bounded (sase-core)

[Bead Pages](../README.md) / [sase-1wi](README.md) / sase-1wi.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1jw.md) · **Assignee:** `sase-1wi.1` · **Size:** medium
**Created:** 2026-12-04 07:11:37 EST · **Closed:** 2026-12-04 07:53:12 EST
**Plan:** [202612/tool\_run\_store\_wal\_bound.md](https://github.com/sase-org/sase--plans/blob/main/202612/tool_run_store_wal_bound.md)

## Description

wal_bound: In sase-core, add a best-effort post-commit wal_checkpoint(TRUNCATE) above a 16 MiB threshold with its own short busy allowance, plus journal_size_limit, and test that sequential open-write-close keeps the WAL bounded.

## Notes

[2026-12-04T12:53:12Z · sase-1wi.1] wal_bound done in sase-core: post-commit wal_checkpoint(TRUNCATE) above 16 MiB with 25ms capped allowance plus journal_size_limit; 4 new wal_bound tests pass; contention suite (16) and sase_core_py bindings (450) pass; full sase tool run check green (exit 0, 12m10s). No wire/binding change so sase revision pin untouched. Live 826MB WAL truncates on first store write after editable-core rebuild (one-time full backfill); rebuild proposal goes through /sase_gate.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wi.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md) | [sase-1wi.1](sase-1wi.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@9311bc4`](https://github.com/sase-org/sase-core/commit/9311bc4b1bff8dad8cc013484d2d988ae19ea163) | feat(tool-run): keep the ToolRun store WAL bounded | [sase-1wi.1](sase-1wi.1.md) | 2026-12-04 07:54:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wi.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wi.1/README.md

<!-- sase:referenced-by:end -->
