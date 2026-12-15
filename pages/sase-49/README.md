# Bead: sase-49 — Project Lifecycle CLI and TUI Implementation Plan

[Bead Pages](../README.md) / sase-49

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-06-01 12:39:25 EDT · **Closed:** 2026-06-01 14:47:49 EDT
**Plan:** /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase\_10/sdd/plans/202606/project\_lifecycle\_cli\_tui.md

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202606/project_lifecycle_cli_tui.md][1] | derived from the plan's `bead_id:` frontmatter field |
| implemented-by | [plan:202606/sase_49_completion_gap.md][2] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202606/project_lifecycle_cli_tui.md
[2]: https://github.com/sase-org/sase--plans/blob/main/202606/sase_49_completion_gap.md

<!-- sase:links:end -->

## Notes

[2026-07-27T19:10:22Z · sase-a1.6] COMMIT: 808fab3ca

[2026-07-27T19:10:22Z · sase-a1.6] [2026-06-01T18:48:11Z · bryanbugyi34@gmail.com] (restored 2026-07-27) COMMIT: e6c0dc71f

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-49.1](sase-49.1.md) | Phase 1: Core Lifecycle Contract | ✓ closed | small | 2026-06-01 | 1 | 2 |
| [sase-49.2](sase-49.2.md) | Phase 2: CLI and Locked Mutation | ✓ closed | small | 2026-06-01 | 1 | 1 |
| [sase-49.3](sase-49.3.md) | Phase 3: Launch Enforcement and Active Defaults | ✓ closed | small | 2026-06-01 | 1 | 1 |
| [sase-49.4](sase-49.4.md) | Phase 4: Broader Project Filtering Integration | ✓ closed | small | 2026-06-01 | 1 | 2 |
| [sase-49.5](sase-49.5.md) | Phase 5: TUI Project Management Panel | ✓ closed | small | 2026-06-01 | 1 | 1 |
| [sase-49.6](sase-49.6.md) | Phase 6: Documentation, Migration Notes, and End-to-End Verification | ✓ closed | small | 2026-06-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-49: Project Lifecycle CLI and TUI Implementation Plan [closed]"]
    n1["sase-49.1: Phase 1: Core Lifecycle Contract [closed]"]
    n2["sase-49.2: Phase 2: CLI and Locked Mutation [closed]"]
    n3["sase-49.3: Phase 3: Launch Enforcement and Active Defaults [closed]"]
    n4["sase-49.4: Phase 4: Broader Project Filtering Integration [closed]"]
    n5["sase-49.5: Phase 5: TUI Project Management Panel [closed]"]
    n6["sase-49.6: Phase 6: Documentation, Migration Notes, and End-to-End Verification [closed]"]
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
| [bbugyi200.athena.sase-49](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49/README.md) | [sase-49](README.md) | 2 |
| [bbugyi200.athena.sase-49.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.1/README.md) | [sase-49.1](sase-49.1.md) | 2 |
| [bbugyi200.athena.sase-49.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.2/README.md) | [sase-49.2](sase-49.2.md) | 1 |
| [bbugyi200.athena.sase-49.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.3/README.md) | [sase-49.3](sase-49.3.md) | 1 |
| [bbugyi200.athena.sase-49.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.4/README.md) | [sase-49.4](sase-49.4.md) | 2 |
| [bbugyi200.athena.sase-49.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.5/README.md) | [sase-49.5](sase-49.5.md) | 1 |
| [bbugyi200.athena.sase-49.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-49.6/README.md) | [sase-49.6](sase-49.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`067360d`](https://github.com/sase-org/sase/commit/067360dfdbb9b8c69b706687e3bc4769f770236a) | feat: add project lifecycle facade (sase-49.1) | [sase-49.1](sase-49.1.md) | 2026-06-01 13:06:47 EDT |
| sase-core | [`sase-core@fe21ab7`](https://github.com/sase-org/sase-core/commit/fe21ab74ea5e7de091fc00a72b377beb0873699c) | feat: add project lifecycle core contract (sase-49.1) | [sase-49.1](sase-49.1.md) | 2026-06-01 13:07:28 EDT |
| sase | [`15efdc0`](https://github.com/sase-org/sase/commit/15efdc09b973edb994270069d1b1ed61530bf532) | feat: add project lifecycle CLI (sase-49.2) | [sase-49.2](sase-49.2.md) | 2026-06-01 13:25:05 EDT |
| sase | [`de1dc17`](https://github.com/sase-org/sase/commit/de1dc1796f85f29eeeb4e142d6bdc6194bcd70fb) | feat: enforce lifecycle launch defaults (sase-49.3) | [sase-49.3](sase-49.3.md) | 2026-06-01 13:42:46 EDT |
| sase | [`39260db`](https://github.com/sase-org/sase/commit/39260db42f168b5ba69946f0cf888309fde0b349) | feat: filter broader project discovery by lifecycle (sase-49.4) | [sase-49.4](sase-49.4.md) | 2026-06-01 14:08:30 EDT |
| sase-core | [`sase-core@6f42e34`](https://github.com/sase-org/sase-core/commit/6f42e3464aba0b41c4daf81235727b03fefe8790) | feat: honor lifecycle filters in agent artifact scans (sase-49.4) | [sase-49.4](sase-49.4.md) | 2026-06-01 14:08:48 EDT |
| sase | [`131b87b`](https://github.com/sase-org/sase/commit/131b87bfe34cfcfa4223cf65ec9b9d7b95081e09) | feat: add project management TUI panel (sase-49.5) | [sase-49.5](sase-49.5.md) | 2026-06-01 14:30:31 EDT |
| sase | [`d5570e2`](https://github.com/sase-org/sase/commit/d5570e2bba5eb563e9acfdcf23065e82368deb89) | chore: document project lifecycle completion (sase-49.6) | [sase-49.6](sase-49.6.md) | 2026-06-01 14:43:16 EDT |
| sase | [`d4cc896`](https://github.com/sase-org/sase/commit/d4cc896e21f0b0982adf15fff99017e9a40da259) | chore: Add SDD prompt and plan for sase\_49\_completion\_gap (sase-49) | [sase-49](README.md) | 2026-06-01 14:48:19 EDT |
| sase | [`43be21e`](https://github.com/sase-org/sase/commit/43be21ed806323667e4b658e941a13f5660b5f41) | fix: enforce workspace claim failures in launch paths (sase-49) | [sase-49](README.md) | 2026-06-01 14:59:05 EDT |
