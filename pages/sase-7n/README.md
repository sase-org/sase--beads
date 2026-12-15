# Bead: sase-7n — Finish the agent-ID and clan grammar integration

[Bead Pages](../README.md) / sase-7n

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 15:04:52 EDT · **Closed:** 2026-07-19 16:24:07 EDT
**Plan:** [202607/finish\_id\_directive\_clan\_integration.md](https://github.com/sase-org/sase--plans/blob/main/202607/finish_id_directive_clan_integration.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/finish_id_directive_clan_integration.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/finish_id_directive_clan_integration.md

<!-- sase:links:end -->

## Description

The Rust core, Python launch layer, editor integrations, and post-epic changes all use the completed %id|%i and declare-once clan grammar without a legacy repeat-planner bridge, after which epic sase-7g is closed and its plan is finalized.

## Notes

[2026-07-19T20:28:34Z · bryanbugyi34@gmail.com] COMMIT: 67c34fc

[2026-07-30T22:08:47Z · bryanbugyi34@gmail.com] [2026-07-19T20:27:59Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: f452c6ba3

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-7n.1](sase-7n.1.md) | Bring the Rust core onto the new directive grammar | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7n.2](sase-7n.2.md) | Remove the compatibility bridge and integrate concurrent work | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-7n.3](sase-7n.3.md) | Verify and land epic sase-7g | ✓ closed | small | 2026-07-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-7n: Finish the agent-ID and clan grammar integration [closed]"]
    n1["sase-7n.1: Bring the Rust core onto the new directive grammar [closed]"]
    n2["sase-7n.2: Remove the compatibility bridge and integrate concurrent work [closed]"]
    n3["sase-7n.3: Verify and land epic sase-7g [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7n.1/README.md) | [sase-7n.1](sase-7n.1.md) | 1 |
| [bbugyi200.athena.sase-7n.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7n.2/README.md) | [sase-7n.2](sase-7n.2.md) | 1 |
| [bbugyi200.athena.sase-7n.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7n.3/README.md) | [sase-7n.3](sase-7n.3.md) | 1 |
| [bbugyi200.athena.sase-7n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-7n.land.md) | [sase-7n](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@23f5be3`](https://github.com/sase-org/sase-core/commit/23f5be378fe50484dd2404af02d379f9d4d98f5c) | feat(agent-launch)!: adopt id directive grammar (sase-7n.1) | [sase-7n.1](sase-7n.1.md) | 2026-07-19 15:18:52 EDT |
| sase | [`dc5b7ea`](https://github.com/sase-org/sase/commit/dc5b7ea8b5cba5b79503068918a81ea285c90539) | refactor: remove legacy repeat planner bridge (sase-7n.2) | [sase-7n.2](sase-7n.2.md) | 2026-07-19 15:34:45 EDT |
| sase--plans | [`sase--plans@c9a7757`](https://github.com/sase-org/sase--plans/commit/c9a7757fcd396ab964a7f2d931e96b0b3f48f466) | docs(plans): mark id directive epic done (sase-7n.3) | [sase-7n.3](sase-7n.3.md) | 2026-07-19 15:54:07 EDT |
| sase | [`f452c6b`](https://github.com/sase-org/sase/commit/f452c6ba36870f87f8b74f9c218b3c6450c57e94) | test: isolate non-lock retry assertion (sase-7n) | [sase-7n](README.md) | 2026-07-19 16:27:59 EDT |
| sase--plans | [`sase--plans@67c34fc`](https://github.com/sase-org/sase--plans/commit/67c34fc59e5d075093618e74b014279c313ca07f) | docs: mark agent ID clan epic plan done (sase-7n) | [sase-7n](README.md) | 2026-07-19 16:28:34 EDT |
