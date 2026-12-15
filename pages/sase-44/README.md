# Bead: sase-44 — sase amd and Project-Managed AGENTS.md

[Bead Pages](../README.md) / sase-44

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-24 17:52:40 EDT · **Closed:** 2026-05-24 19:31:01 EDT
**Plan:** [202605/amd\_command.md](https://github.com/sase-org/sase--plans/blob/main/202605/amd_command.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/amd_command.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/amd_command.md

<!-- sase:links:end -->

## Notes

[2026-05-24T23:33:51Z · bryanbugyi34@gmail.com] COMMIT: 361b4b467

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-44.1](sase-44.1.md) | Phase 1: Config Contract and CLI Skeleton | ✓ closed | small | 2026-05-24 | 1 | 1 |
| [sase-44.2](sase-44.2.md) | Phase 2: AMD Init Engine | ✓ closed | small | 2026-05-24 | 1 | 1 |
| [sase-44.3](sase-44.3.md) | Phase 3: Init Registry and Memory Synchronization | ✓ closed | small | 2026-05-24 | 1 | 1 |
| [sase-44.4](sase-44.4.md) | Phase 4: sase amd list | ✓ closed | small | 2026-05-24 | 1 | 1 |
| [sase-44.5](sase-44.5.md) | Phase 5: Repo Migration, Docs, and Examples | ✓ closed | small | 2026-05-24 | 1 | 1 |
| [sase-44.6](sase-44.6.md) | Phase 6: Verification and Acceptance | ✓ closed | small | 2026-05-24 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-44: sase amd and Project-Managed AGENTS.md [closed]"]
    n1["sase-44.1: Phase 1: Config Contract and CLI Skeleton [closed]"]
    n2["sase-44.2: Phase 2: AMD Init Engine [closed]"]
    n3["sase-44.3: Phase 3: Init Registry and Memory Synchronization [closed]"]
    n4["sase-44.4: Phase 4: sase amd list [closed]"]
    n5["sase-44.5: Phase 5: Repo Migration, Docs, and Examples [closed]"]
    n6["sase-44.6: Phase 6: Verification and Acceptance [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-44.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-44.1/README.md) | [sase-44.1](sase-44.1.md) | 1 |
| [bbugyi200.athena.sase-44.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-44.2/README.md) | [sase-44.2](sase-44.2.md) | 1 |
| [bbugyi200.athena.sase-44.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-44.3/README.md) | [sase-44.3](sase-44.3.md) | 1 |
| [bbugyi200.athena.sase-44.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-44.4/README.md) | [sase-44.4](sase-44.4.md) | 1 |
| [bbugyi200.athena.sase-44.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-44.5/README.md) | [sase-44.5](sase-44.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5a07052`](https://github.com/sase-org/sase/commit/5a0705214207a9b7ebe17fac0828de93dd8c858d) | feat: add AMD CLI skeleton (sase-44.1) | [sase-44.1](sase-44.1.md) | 2026-05-24 18:15:29 EDT |
| sase | [`da42489`](https://github.com/sase-org/sase/commit/da4248906b3cdc08c445c972ea91b4e978551976) | feat: implement AMD init engine (sase-44.2) | [sase-44.2](sase-44.2.md) | 2026-05-24 18:30:40 EDT |
| sase | [`5e92e2f`](https://github.com/sase-org/sase/commit/5e92e2fc30bcaac1f3293ea8a496ba50dae8199d) | feat: sync AMD-managed instructions during memory init (sase-44.3) | [sase-44.3](sase-44.3.md) | 2026-05-24 18:46:33 EDT |
| sase | [`5ba2242`](https://github.com/sase-org/sase/commit/5ba2242b2f4cd16893b8995db0f4e98c0c91340a) | feat: add AMD inventory listing (sase-44.4) | [sase-44.4](sase-44.4.md) | 2026-05-24 19:01:10 EDT |
| sase | [`98784db`](https://github.com/sase-org/sase/commit/98784db6dd885f45792e6537f2ba973bb96e3f5e) | feat: enable AMD-managed project instructions (sase-44.5) | [sase-44.5](sase-44.5.md) | 2026-05-24 19:13:46 EDT |
