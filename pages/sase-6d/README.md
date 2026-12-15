# Bead: sase-6d — Canonical SASE directories for project and home content

[Bead Pages](../README.md) / sase-6d

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-16 12:37:40 EDT · **Closed:** 2026-07-16 16:59:33 EDT
**Plan:** [202607/canonical\_sase\_directories.md](https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/canonical_sase_directories.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/canonical_sase_directories.md

<!-- sase:links:end -->

## Description

Project-local configuration, xprompts, and memory, plus home-managed xprompts and memory, live under one canonical sase/ tree without breaking unmigrated projects, and every enabled project, integration, document, and infographic reflects the new layout.

## Notes

[2026-07-16T21:12:22Z · bryanbugyi34@gmail.com] COMMIT: 5bd5d2b

[2026-07-30T21:58:10Z · bryanbugyi34@gmail.com] [2026-07-16T21:11:07Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 09e4df85e

[2026-07-30T21:58:15Z · bryanbugyi34@gmail.com] [2026-07-16T21:11:46Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 50809bdb8

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-6d.1](sase-6d.1.md) | Canonical layout contract and compatibility policy | ✓ closed | small | 2026-07-16 | 1 | 2 |
| [sase-6d.2](sase-6d.2.md) | Project config and xprompt runtime migration | ✓ closed | small | 2026-07-16 | 1 | 2 |
| [sase-6d.3](sase-6d.3.md) | Memory and agent-document runtime migration | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.4](sase-6d.4.md) | Rust catalog and editor integration alignment | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.5](sase-6d.5.md) | SASE project-local content migration | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.6](sase-6d.6.md) | Enabled projects and chezmoi home migration | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.7](sase-6d.7.md) | Documentation and migration guidance refresh | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.8](sase-6d.8.md) | GPT Image infographic regeneration and review | ✓ closed | small | 2026-07-16 | 1 | 1 |
| [sase-6d.9](sase-6d.9.md) | Cross-project migration and regression validation | ✓ closed | small | 2026-07-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-6d: Canonical SASE directories for project and home content [closed]"]
    n1["sase-6d.1: Canonical layout contract and compatibility policy [closed]"]
    n2["sase-6d.2: Project config and xprompt runtime migration [closed]"]
    n3["sase-6d.3: Memory and agent-document runtime migration [closed]"]
    n4["sase-6d.4: Rust catalog and editor integration alignment [closed]"]
    n5["sase-6d.5: SASE project-local content migration [closed]"]
    n6["sase-6d.6: Enabled projects and chezmoi home migration [closed]"]
    n7["sase-6d.7: Documentation and migration guidance refresh [closed]"]
    n8["sase-6d.8: GPT Image infographic regeneration and review [closed]"]
    n9["sase-6d.9: Cross-project migration and regression validation [closed]"]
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
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n2 -.-> n6
    n3 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6d](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6d.md) | [sase-6d](README.md) | 3 |
| [bbugyi200.athena.sase-6d.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.1/README.md) | [sase-6d.1](sase-6d.1.md) | 2 |
| [bbugyi200.athena.sase-6d.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.2/README.md) | [sase-6d.2](sase-6d.2.md) | 2 |
| [bbugyi200.athena.sase-6d.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.3/README.md) | [sase-6d.3](sase-6d.3.md) | 1 |
| [bbugyi200.athena.sase-6d.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.4/README.md) | [sase-6d.4](sase-6d.4.md) | 1 |
| [bbugyi200.athena.sase-6d.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.5/README.md) | [sase-6d.5](sase-6d.5.md) | 1 |
| [bbugyi200.athena.sase-6d.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.6/README.md) | [sase-6d.6](sase-6d.6.md) | 1 |
| [bbugyi200.athena.sase-6d.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-6d.7.md) | [sase-6d.7](sase-6d.7.md) | 1 |
| [bbugyi200.athena.sase-6d.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.8/README.md) | [sase-6d.8](sase-6d.8.md) | 1 |
| [bbugyi200.athena.sase-6d.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6d.9/README.md) | [sase-6d.9](sase-6d.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@106a2f3`](https://github.com/sase-org/sase-core/commit/106a2f3f17178ddf52783f1c0ea2ba9f69fd0f08) | feat: define canonical SASE content layout contract (sase-6d.1) | [sase-6d.1](sase-6d.1.md) | 2026-07-16 13:04:55 EDT |
| sase | [`f4365f3`](https://github.com/sase-org/sase/commit/f4365f30968d627dd114a1e37ad8534ec5192b89) | feat: expose canonical SASE content layout (sase-6d.1) | [sase-6d.1](sase-6d.1.md) | 2026-07-16 13:05:52 EDT |
| sase | [`21dfb11`](https://github.com/sase-org/sase/commit/21dfb110a47f7e45cbff8199d58b3e9e32c3745a) | feat(memory): migrate runtime to canonical sase paths (sase-6d.3) | [sase-6d.3](sase-6d.3.md) | 2026-07-16 13:44:50 EDT |
| sase | [`01a1adb`](https://github.com/sase-org/sase/commit/01a1adbe73866475de7c068fa3637d2a0009e0c8) | feat: migrate project config and xprompt runtime paths (sase-6d.2) | [sase-6d.2](sase-6d.2.md) | 2026-07-16 13:47:19 EDT |
| sase | [`6dbd568`](https://github.com/sase-org/sase/commit/6dbd5688ef77df23640164328b26f794e304244e) | fix: reconcile memory init config path API (sase-6d.2) | [sase-6d.2](sase-6d.2.md) | 2026-07-16 13:51:09 EDT |
| sase-core | [`sase-core@287fc8a`](https://github.com/sase-org/sase-core/commit/287fc8a64d09fc67376210dd18c8e5dfcfb6dfba) | feat: align catalog with canonical SASE paths (sase-6d.4) | [sase-6d.4](sase-6d.4.md) | 2026-07-16 14:14:49 EDT |
| sase | [`5894a48`](https://github.com/sase-org/sase/commit/5894a487f32be50e247db0819b0f9429ecaf1731) | feat: migrate project content to canonical sase tree (sase-6d.5) | [sase-6d.5](sase-6d.5.md) | 2026-07-16 14:23:13 EDT |
| sase | [`8985b05`](https://github.com/sase-org/sase/commit/8985b05247d25a5994685c956868e28d12468271) | fix: isolate nested external repository identity (sase-6d.6) | [sase-6d.6](sase-6d.6.md) | 2026-07-16 14:23:46 EDT |
| sase | [`0bf8eb0`](https://github.com/sase-org/sase/commit/0bf8eb0d90f85f1ae98f9216766587c88ee6541a) | docs: document canonical SASE content layout (sase-6d.7) | [sase-6d.7](sase-6d.7.md) | 2026-07-16 15:12:46 EDT |
| sase | [`e4ed0cb`](https://github.com/sase-org/sase/commit/e4ed0cbc80fd14524a8b2895fed2c6547317f393) | chore: refresh SASE architecture diagrams (sase-6d.8) | [sase-6d.8](sase-6d.8.md) | 2026-07-16 15:50:46 EDT |
| sase | [`1a39e38`](https://github.com/sase-org/sase/commit/1a39e3872aa5e2aae02105453b7016d97d4c98f0) | docs: finish canonical SASE path cleanup (sase-6d.9) | [sase-6d.9](sase-6d.9.md) | 2026-07-16 16:33:07 EDT |
| sase | [`aa38ebf`](https://github.com/sase-org/sase/commit/aa38ebf34fc2be9484d5b06f2c79c05a4e062725) | refactor!: remove unused content layout entry points (sase-6d) | [sase-6d](README.md) | 2026-07-16 17:11:11 EDT |
| sase | [`50809bd`](https://github.com/sase-org/sase/commit/50809bdb85382fe20e9e502e2f14b15c37490728) | test: stabilize xprompt save visual snapshots (sase-6d) | [sase-6d](README.md) | 2026-07-16 17:11:46 EDT |
| sase--plans | [`sase--plans@b087692`](https://github.com/sase-org/sase--plans/commit/b087692add39745c968ce8087cc4165425a54300) | docs: mark canonical directories plan done (sase-6d) | [sase-6d](README.md) | 2026-07-16 17:12:28 EDT |
