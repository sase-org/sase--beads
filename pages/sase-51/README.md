# Bead: sase-51 — Rename Configured Sibling Repos To linked\_repos

[Bead Pages](../README.md) / sase-51

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-20 13:51:24 EDT · **Closed:** 2026-06-20 17:47:13 EDT
**Plan:** [202606/linked\_repos\_rename\_codex.md](https://github.com/sase-org/sase--plans/blob/main/202606/linked_repos_rename_codex.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/linked_repos_rename_codex.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/linked_repos_rename_codex.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-51.1](sase-51.1.md) | Phase 1: Compatibility Foundation In SASE | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-51.2](sase-51.2.md) | Phase 2: Runtime Call-Site Migration In SASE | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-51.3](sase-51.3.md) | Phase 3: Public Config, Schema, Docs, And SASE Repo Config | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-51.4](sase-51.4.md) | Phase 4: Compatibility Audit And Deprecation Guardrails | ✓ closed | small | 2026-06-20 | 1 | 1 |
| [sase-51.5](sase-51.5.md) | Phase 5: Maintained Local Configuration Sweep | ✓ closed | small | 2026-06-20 | 0 | 0 |
| [sase-51.6](sase-51.6.md) | Phase 6: bob-cli Config Migration And Commit | ✓ closed | small | 2026-06-20 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-51: Rename Configured Sibling Repos To linked_repos [closed]"]
    n1["sase-51.1: Phase 1: Compatibility Foundation In SASE [closed]"]
    n2["sase-51.2: Phase 2: Runtime Call-Site Migration In SASE [closed]"]
    n3["sase-51.3: Phase 3: Public Config, Schema, Docs, And SASE Repo Config [closed]"]
    n4["sase-51.4: Phase 4: Compatibility Audit And Deprecation Guardrails [closed]"]
    n5["sase-51.5: Phase 5: Maintained Local Configuration Sweep [closed]"]
    n6["sase-51.6: Phase 6: bob-cli Config Migration And Commit [closed]"]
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
| [bbugyi200.athena.sase-51.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-51.1/README.md) | [sase-51.1](sase-51.1.md) | 1 |
| [bbugyi200.athena.sase-51.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-51.2/README.md) | [sase-51.2](sase-51.2.md) | 1 |
| [bbugyi200.athena.sase-51.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-51.3/README.md) | [sase-51.3](sase-51.3.md) | 1 |
| [bbugyi200.athena.sase-51.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-51.4/README.md) | [sase-51.4](sase-51.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`81ef778`](https://github.com/sase-org/sase/commit/81ef778a1aba18535e8244dc6cfe091ae6efb190) | feat(linked\_repos): add canonical linked\_repos module with sibling\_repos compat (sase-51.1) | [sase-51.1](sase-51.1.md) | 2026-06-20 14:33:52 EDT |
| sase | [`56031dd`](https://github.com/sase-org/sase/commit/56031ddb995c4454c250e8f48e8af42943393cfa) | refactor(linked\_repos): migrate runtime call-sites to canonical module (sase-51.2) | [sase-51.2](sase-51.2.md) | 2026-06-20 15:02:39 EDT |
| sase | [`b0f316a`](https://github.com/sase-org/sase/commit/b0f316ab71ef2d7371c22d92f406755fd7169a0d) | feat(config): surface linked\_repos as the public configured-repo key (sase-51.3) | [sase-51.3](sase-51.3.md) | 2026-06-20 16:10:27 EDT |
| sase | [`d5f3fca`](https://github.com/sase-org/sase/commit/d5f3fca9269bf7cbb9bb3e08826bcccc513ac439) | feat(config): warn on deprecated sibling\_repos key (sase-51.4) | [sase-51.4](sase-51.4.md) | 2026-06-20 16:37:08 EDT |
