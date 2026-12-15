# Bead: sase-61 — Agent-Facing sase plan validate + Structured Epic Frontmatter

[Bead Pages](../README.md) / sase-61

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-14 12:45:08 EDT · **Closed:** 2026-07-14 15:09:22 EDT
**Plan:** [202607/plan\_validate\_command\_1.md](https://github.com/sase-org/sase--plans/blob/main/202607/plan_validate_command_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/plan_validate_command_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/plan_validate_command_1.md

<!-- sase:links:end -->

## Notes

[2026-07-14T19:12:18Z · bryanbugyi34@gmail.com] COMMIT: beeefa6c2

[2026-07-30T21:52:31Z · bryanbugyi34@gmail.com] [2026-07-14T19:10:35Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 0eccb6a

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-61.1](sase-61.1.md) | sase-core — plan frontmatter schema model + validation engine | ✓ closed | small | 2026-07-14 | 1 | 1 |
| [sase-61.2](sase-61.2.md) | sase plan validate CLI command + Python facade | ✓ closed | small | 2026-07-14 | 1 | 1 |
| [sase-61.3](sase-61.3.md) | Propose-time gate + agent planning-loop updates | ✓ closed | small | 2026-07-14 | 1 | 1 |
| [sase-61.4](sase-61.4.md) | Epic-approval validation gate | ✓ closed | small | 2026-07-14 | 1 | 1 |
| [sase-61.5](sase-61.5.md) | Deterministic epic bead creation + auto sase bead work + retire bd/new\_epic | ✓ closed | small | 2026-07-14 | 1 | 1 |
| [sase-61.6](sase-61.6.md) | CI and commit-path enforcement for committed plan files | ✓ closed | small | 2026-07-14 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-61: Agent-Facing sase plan validate + Structured Epic Frontmatter [closed]"]
    n1["sase-61.1: sase-core — plan frontmatter schema model + validation engine [closed]"]
    n2["sase-61.2: sase plan validate CLI command + Python facade [closed]"]
    n3["sase-61.3: Propose-time gate + agent planning-loop updates [closed]"]
    n4["sase-61.4: Epic-approval validation gate [closed]"]
    n5["sase-61.5: Deterministic epic bead creation + auto sase bead work + retire bd/new_epic [closed]"]
    n6["sase-61.6: CI and commit-path enforcement for committed plan files [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n6
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-61](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-61.md) | [sase-61](README.md) | 1 |
| [bbugyi200.athena.sase-61.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.1/README.md) | [sase-61.1](sase-61.1.md) | 1 |
| [bbugyi200.athena.sase-61.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.2/README.md) | [sase-61.2](sase-61.2.md) | 1 |
| [bbugyi200.athena.sase-61.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.3/README.md) | [sase-61.3](sase-61.3.md) | 1 |
| [bbugyi200.athena.sase-61.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.4/README.md) | [sase-61.4](sase-61.4.md) | 1 |
| [bbugyi200.athena.sase-61.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.5/README.md) | [sase-61.5](sase-61.5.md) | 1 |
| [bbugyi200.athena.sase-61.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-61.6/README.md) | [sase-61.6](sase-61.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@717300e`](https://github.com/sase-org/sase-core/commit/717300ef9fc314969259fa2975c34d77e79772e3) | feat(plan): add strict frontmatter validation (sase-61.1) | [sase-61.1](sase-61.1.md) | 2026-07-14 13:03:41 EDT |
| sase | [`4881a04`](https://github.com/sase-org/sase/commit/4881a04bfa1ede8580925fe14bae6935ca1eb620) | feat(plan): add strict plan validation command (sase-61.2) | [sase-61.2](sase-61.2.md) | 2026-07-14 13:25:09 EDT |
| sase | [`d2e9613`](https://github.com/sase-org/sase/commit/d2e9613a8ad23368037fcb1c0161e4e1a6480273) | feat(plan): validate plans before proposal (sase-61.3) | [sase-61.3](sase-61.3.md) | 2026-07-14 13:41:47 EDT |
| sase | [`b33ef20`](https://github.com/sase-org/sase/commit/b33ef206cfa69408823d1b681b2b82f2eb20fe2d) | feat(sdd): enforce committed plan schema cutover (sase-61.6) | [sase-61.6](sase-61.6.md) | 2026-07-14 13:49:51 EDT |
| sase | [`bc32fb8`](https://github.com/sase-org/sase/commit/bc32fb844cdc36181f824c2bfa78fcda7e9c6548) | feat: validate tiered plans before approval (sase-61.4) | [sase-61.4](sase-61.4.md) | 2026-07-14 13:54:36 EDT |
| sase | [`9ef9688`](https://github.com/sase-org/sase/commit/9ef9688c8bc2856466c2d57d0daa3ac132271ebd) | feat!: launch approved epics from structured plans (sase-61.5) | [sase-61.5](sase-61.5.md) | 2026-07-14 14:34:35 EDT |
| sase | [`beeefa6`](https://github.com/sase-org/sase/commit/beeefa6c2b358bf36a79f172d2274e13275d9afe) | fix: require plan validation core bindings (sase-61) | [sase-61](README.md) | 2026-07-14 15:12:17 EDT |
