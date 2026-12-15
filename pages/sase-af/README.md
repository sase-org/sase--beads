# Bead: sase-af — Lane-level runner-slot gating for AXE lumberjacks

[Bead Pages](../README.md) / sase-af

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-af.land`
**Created:** 2026-07-28 08:54:03 EDT · **Closed:** 2026-07-28 11:48:39 EDT
**Plan:** [202607/lumberjack\_wait\_runners.md](https://github.com/sase-org/sase--plans/blob/main/202607/lumberjack_wait_runners.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/lumberjack_wait_runners.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/lumberjack_wait_runners.md

<!-- sase:links:end -->

## Description

Every agent an AXE lumberjack launches from a script chop proposal carries a `%wait(runners=N)` directive taken from a new `axe.lumberjacks.<name>.wait_runners` config key, so the `code_quality` lane can be configured to hold its audit agents until the machine is quiet instead of competing with ordinary work for the global runner pool.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-af.1](sase-af.1.md) | Rust core accepts the lumberjack wait\_runners key | ✓ closed | medium | 2026-07-28 | 1 | 1 |
| [sase-af.2](sase-af.2.md) | Plumb wait\_runners through sase and inject the directive | ✓ closed | medium | 2026-07-28 | 1 | 1 |
| [sase-af.3](sase-af.3.md) | Require the published core and turn the lane on | ✓ closed | small | 2026-07-28 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-af: Lane-level runner-slot gating for AXE lumberjacks [closed]"]
    n1["sase-af.1: Rust core accepts the lumberjack wait_runners key [closed]"]
    n2["sase-af.2: Plumb wait_runners through sase and inject the directive [closed]"]
    n3["sase-af.3: Require the published core and turn the lane on [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-af.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-af.1/README.md) | [sase-af.1](sase-af.1.md) | 1 |
| [bbugyi200.athena.sase-af.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-af.2/README.md) | [sase-af.2](sase-af.2.md) | 1 |
| [bbugyi200.athena.sase-af.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-af.3/README.md) | [sase-af.3](sase-af.3.md) | 2 |
| [bbugyi200.athena.sase-af.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-af.land.md) | [sase-af](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@717b5b9`](https://github.com/sase-org/sase-core/commit/717b5b924bebe6a9f72cfed6a59e30c5d1f5281c) | feat: validate lumberjack wait runner limits (sase-af.1) | [sase-af.1](sase-af.1.md) | 2026-07-28 09:01:55 EDT |
| sase | [`bd630ec`](https://github.com/sase-org/sase/commit/bd630ec7316770881d33fb16b8b822e9a2a25948) | feat(axe): gate lumberjack launches by runner capacity (sase-af.2) | [sase-af.2](sase-af.2.md) | 2026-07-28 09:36:16 EDT |
| sase | [`c9978ed`](https://github.com/sase-org/sase/commit/c9978edf4d866fedd32245112b133ac6ad36ef05) | build(deps): require sase-core-rs 0.12.2 (sase-af.3) | [sase-af.3](sase-af.3.md) | 2026-07-28 10:48:59 EDT |
| sase--plans | [`sase--plans@07b4c8b`](https://github.com/sase-org/sase--plans/commit/07b4c8b8add6a95cd16f880b65c4b2f973b94f7b) | docs: repair plan provenance header (sase-af.3) | [sase-af.3](sase-af.3.md) | 2026-07-28 10:50:36 EDT |
| sase | [`a643a86`](https://github.com/sase-org/sase/commit/a643a864c33b1eb864f570c9e009ff89d313a69f) | fix(sdd): keep published core integration commit-safe (sase-af) | [sase-af](README.md) | 2026-07-28 12:18:15 EDT |
| sase--plans | [`sase--plans@c4490ad`](https://github.com/sase-org/sase--plans/commit/c4490ad955b194c70f9accc0ca659e1b1c64f003) | docs(plan): mark lumberjack wait-runners epic done (sase-af) | [sase-af](README.md) | 2026-07-28 12:20:35 EDT |
