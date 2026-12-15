# Bead: sase-6x — Tribe next-entity targeting for %wait and

[Bead Pages](../README.md) / sase-6x

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-18 18:08:26 EDT · **Closed:** 2026-07-22 06:23:40 EDT
**Plan:** [202607/tribe\_wait\_fork\_targets.md](https://github.com/sase-org/sase--plans/blob/main/202607/tribe_wait_fork_targets.md)

## Previously Closed

> ↺ Closed 2026-07-19T00:14:33Z · (unrecorded)
>
> (none)
>
> Reopened 2026-07-19T00:28:24Z by a status update

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/tribe_wait_fork_targets.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/tribe_wait_fork_targets.md

<!-- sase:links:end -->

## Description

%wait and #fork accept @<tribe> targets that bind to the very next agent or agent clan that joins that tribe, and forking an agent clan injects a lean context block (every member's prompt plus reply statistics and metadata) instead of full member transcripts.

## Notes

[2026-07-19T00:18:14Z · bryanbugyi34@gmail.com] COMMIT: a27bf53

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6x.1](sase-6x.1.md) | Tribe wait targeting | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6x.2](sase-6x.2.md) | Clan fork context blocks | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6x.3](sase-6x.3.md) | Fork tribe targets | ✓ closed | small | 2026-07-18 | 1 | 1 |
| [sase-6x.4](sase-6x.4.md) | Completion, docs, and end-to-end exercises | ✓ closed | small | 2026-07-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6x: Tribe next-entity targeting for %wait and [closed]"]
    n1["sase-6x.1: Tribe wait targeting [closed]"]
    n2["sase-6x.2: Clan fork context blocks [closed]"]
    n3["sase-6x.3: Fork tribe targets [closed]"]
    n4["sase-6x.4: Completion, docs, and end-to-end exercises [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6x.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6x.1/README.md) | [sase-6x.1](sase-6x.1.md) | 1 |
| [bbugyi200.athena.sase-6x.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6x.2/README.md) | [sase-6x.2](sase-6x.2.md) | 1 |
| [bbugyi200.athena.sase-6x.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6x.3/README.md) | [sase-6x.3](sase-6x.3.md) | 1 |
| [bbugyi200.athena.sase-6x.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6x.4/README.md) | [sase-6x.4](sase-6x.4.md) | 1 |
| [bbugyi200.athena.sase-6x.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6x.land.md) | [sase-6x](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7495f70`](https://github.com/sase-org/sase/commit/7495f70331ed21ec1a8cfcca31ef228e430ad23a) | feat: add clan context to fork prompts (sase-6x.2) | [sase-6x.2](sase-6x.2.md) | 2026-07-18 18:36:04 EDT |
| sase | [`cee14d4`](https://github.com/sase-org/sase/commit/cee14d43807b0c0491a89f83d99254aebefe4fac) | feat!: support tribe wait targeting (sase-6x.1) | [sase-6x.1](sase-6x.1.md) | 2026-07-18 18:45:53 EDT |
| sase | [`1759721`](https://github.com/sase-org/sase/commit/175972194b41fc4e5c468968c9a41c5ee4140359) | feat: support tribe targets in fork workflows (sase-6x.3) | [sase-6x.3](sase-6x.3.md) | 2026-07-18 19:05:15 EDT |
| sase | [`bebd7cf`](https://github.com/sase-org/sase/commit/bebd7cf85c9d0f19bf97100e7a2225e067e9f7ea) | feat(tui): complete tribe targets in wait and fork (sase-6x.4) | [sase-6x.4](sase-6x.4.md) | 2026-07-18 19:23:07 EDT |
| sase--plans | [`sase--plans@a27bf53`](https://github.com/sase-org/sase--plans/commit/a27bf53c8502fe5f2b968117165df416bd1905ea) | docs: mark tribe wait fork plan done (sase-6x) | [sase-6x](README.md) | 2026-07-18 20:18:14 EDT |
