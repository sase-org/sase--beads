# Bead: sase-6n — Split agent clans, sequential families, and tribes

[Bead Pages](../README.md) / sase-6n

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-17 17:34:42 EDT · **Closed:** 2026-07-18 09:42:01 EDT
**Plan:** [202607/agent\_clans\_families\_tribes.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_clans_families_tribes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_clans_families_tribes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_clans_families_tribes.md

<!-- sase:links:end -->

## Description

Parallel agent groups become named "clans" (never agents themselves, with reserved names, hood-scoped members, correct wall-clock runtimes, and a three-level Agents-tab tree), sequential plan-chain groups remain "families" (created by rename-on-attach, never single-member), and groups/tags become "tribes" (%tribe, @-prefixed). Epics and the research_swarm xprompt migrate to the new model.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6n.1](sase-6n.1.md) | Clan wire model and runtime aggregation in sase-core | ✓ closed | small | 2026-07-17 | 1 | 2 |
| [sase-6n.2](sase-6n.2.md) | %clan directive, clan registry, and launch validation | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.3](sase-6n.3.md) | %tribe directive, CLI, and @-prefix display | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.4](sase-6n.4.md) | Sequential families via rename-on-attach | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.5](sase-6n.5.md) | Epic migration to clans and the @epic tribe | ✓ closed | small | 2026-07-17 | 1 | 2 |
| [sase-6n.6](sase-6n.6.md) | Three-level Agents-tab tree and clan runtime column | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.7](sase-6n.7.md) | Aggregate clan metadata panel | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.8](sase-6n.8.md) | Glossary, docs, and chezmoi migration | ✓ closed | small | 2026-07-17 | 1 | 1 |
| [sase-6n.9](sase-6n.9.md) | End-to-end clan exercises | ✓ closed | small | 2026-07-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6n: Split agent clans, sequential families, and tribes [closed]"]
    n1["sase-6n.1: Clan wire model and runtime aggregation in sase-core [closed]"]
    n2["sase-6n.2: %clan directive, clan registry, and launch validation [closed]"]
    n3["sase-6n.3: %tribe directive, CLI, and @-prefix display [closed]"]
    n4["sase-6n.4: Sequential families via rename-on-attach [closed]"]
    n5["sase-6n.5: Epic migration to clans and the @epic tribe [closed]"]
    n6["sase-6n.6: Three-level Agents-tab tree and clan runtime column [closed]"]
    n7["sase-6n.7: Aggregate clan metadata panel [closed]"]
    n8["sase-6n.8: Glossary, docs, and chezmoi migration [closed]"]
    n9["sase-6n.9: End-to-end clan exercises [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n1 -.-> n6
    n2 -.-> n4
    n2 -.-> n5
    n2 -.-> n6
    n3 -.-> n5
    n4 -.-> n8
    n5 -.-> n8
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.1/README.md) | [sase-6n.1](sase-6n.1.md) | 2 |
| [bbugyi200.athena.sase-6n.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.2/README.md) | [sase-6n.2](sase-6n.2.md) | 1 |
| [bbugyi200.athena.sase-6n.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.3/README.md) | [sase-6n.3](sase-6n.3.md) | 1 |
| [bbugyi200.athena.sase-6n.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.4/README.md) | [sase-6n.4](sase-6n.4.md) | 1 |
| [bbugyi200.athena.sase-6n.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.5/README.md) | [sase-6n.5](sase-6n.5.md) | 2 |
| [bbugyi200.athena.sase-6n.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.6/README.md) | [sase-6n.6](sase-6n.6.md) | 1 |
| [bbugyi200.athena.sase-6n.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.7/README.md) | [sase-6n.7](sase-6n.7.md) | 1 |
| [bbugyi200.athena.sase-6n.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.8/README.md) | [sase-6n.8](sase-6n.8.md) | 1 |
| [bbugyi200.athena.sase-6n.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6n.9/README.md) | [sase-6n.9](sase-6n.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b317a43`](https://github.com/sase-org/sase-core/commit/b317a431d6c4e24bb76917a4b51aec5a7501ef74) | feat(runtime): aggregate clan wall-clock runtime (sase-6n.1) | [sase-6n.1](sase-6n.1.md) | 2026-07-17 18:01:35 EDT |
| sase | [`35c44d8`](https://github.com/sase-org/sase/commit/35c44d8221717b7c70c9e1552402f2d51901f33c) | feat(runtime): expose clan wall-clock aggregation (sase-6n.1) | [sase-6n.1](sase-6n.1.md) | 2026-07-17 18:02:23 EDT |
| sase | [`01661d3`](https://github.com/sase-org/sase/commit/01661d3c9b965e3fb86afd4000b2c43122f2e42f) | feat(agent)!: replace group terminology with tribes (sase-6n.3) | [sase-6n.3](sase-6n.3.md) | 2026-07-17 18:06:06 EDT |
| sase | [`f3bc42c`](https://github.com/sase-org/sase/commit/f3bc42caaee2d60fdfa1fee6e49d9c8ed7631fc5) | feat(xprompt)!: replace parallel family launches with clans (sase-6n.2) | [sase-6n.2](sase-6n.2.md) | 2026-07-17 18:42:43 EDT |
| sase-core | [`sase-core@e9edd17`](https://github.com/sase-org/sase-core/commit/e9edd179ad62e32f9dc84076d792b1e23533f80b) | feat(bead)!: suffix epic land agent names (sase-6n.5) | [sase-6n.5](sase-6n.5.md) | 2026-07-17 19:17:54 EDT |
| sase | [`d1e772f`](https://github.com/sase-org/sase/commit/d1e772f646e2d421ba087569b330252d9edfabb5) | feat(bead)!: migrate epic launches to clans (sase-6n.5) | [sase-6n.5](sase-6n.5.md) | 2026-07-17 19:19:35 EDT |
| sase | [`21d995c`](https://github.com/sase-org/sase/commit/21d995ce59c5b684e06ee947288e95dd07bec0b8) | feat(ace): add clan hierarchy to agents tab (sase-6n.6) | [sase-6n.6](sase-6n.6.md) | 2026-07-17 19:41:18 EDT |
| sase | [`01da419`](https://github.com/sase-org/sase/commit/01da41927a323008f378f2a377d76405a4731135) | feat(agent)!: persist sequential family promotion (sase-6n.4) | [sase-6n.4](sase-6n.4.md) | 2026-07-17 19:44:01 EDT |
| sase | [`8119612`](https://github.com/sase-org/sase/commit/8119612f48bf8fe0b68075993db2e8bdce75d3d5) | feat(tui): add aggregate clan detail panel (sase-6n.7) | [sase-6n.7](sase-6n.7.md) | 2026-07-17 20:08:57 EDT |
| sase | [`325efd1`](https://github.com/sase-org/sase/commit/325efd1529b9f55f91f21c121a99f603d5e3c157) | docs: document agent clans, families, and tribes (sase-6n.8) | [sase-6n.8](sase-6n.8.md) | 2026-07-17 20:44:21 EDT |
| sase | [`c98fd78`](https://github.com/sase-org/sase/commit/c98fd786744734fe7aee6ffeff247c250b5c0e56) | perf(ace): defer runtime ticks during navigation (sase-6n.9) | [sase-6n.9](sase-6n.9.md) | 2026-07-17 22:04:48 EDT |
