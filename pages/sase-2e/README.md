# Bead: sase-2e — Permanent Agent Names

[Bead Pages](../README.md) / sase-2e

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-08 20:05:29 EDT · **Closed:** 2026-05-08 21:39:32 EDT
**Plan:** [202605/permanent\_agent\_names.md](https://github.com/sase-org/sase--plans/blob/main/202605/permanent_agent_names.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/permanent_agent_names.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/permanent_agent_names.md

<!-- sase:links:end -->

## Notes

[2026-05-09T00:05:29Z · bryanbugyi34@gmail.com] COMMIT: abf5a861

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-2e.1](sase-2e.1.md) | Phase 1: Registry and Fast Name Allocation | ✓ closed | small | 2026-05-08 | 0 | 1 |
| [sase-2e.2](sase-2e.2.md) | Phase 2: Stop All Lifecycle Renames | ✓ closed | small | 2026-05-08 | 0 | 2 |
| [sase-2e.3](sase-2e.3.md) | Phase 3: Launch-Time Validation, Cancellation, and Forced Reuse | ✓ closed | small | 2026-05-08 | 0 | 1 |
| [sase-2e.4](sase-2e.4.md) | Phase 4: Historical Auto-Name Migration and Namespace Reset | ✓ closed | small | 2026-05-08 | 0 | 1 |
| [sase-2e.5](sase-2e.5.md) | Phase 5: Wipe/Delete Semantics for Forced Reuse | ✓ closed | small | 2026-05-08 | 0 | 1 |
| [sase-2e.6](sase-2e.6.md) | Phase 6: Performance, Integration, and Cleanup | ✓ closed | small | 2026-05-08 | 0 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-2e: Permanent Agent Names [closed]"]
    n1["sase-2e.1: Phase 1: Registry and Fast Name Allocation [closed]"]
    n2["sase-2e.2: Phase 2: Stop All Lifecycle Renames [closed]"]
    n3["sase-2e.3: Phase 3: Launch-Time Validation, Cancellation, and Forced Reuse [closed]"]
    n4["sase-2e.4: Phase 4: Historical Auto-Name Migration and Namespace Reset [closed]"]
    n5["sase-2e.5: Phase 5: Wipe/Delete Semantics for Forced Reuse [closed]"]
    n6["sase-2e.6: Phase 6: Performance, Integration, and Cleanup [closed]"]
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

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b891b9d`](https://github.com/sase-org/sase/commit/b891b9df8297b70b3cbe90af792070add6c93ba7) | feat: add permanent agent name registry (sase-2e.1) | [sase-2e.1](sase-2e.1.md) | 2026-05-08 20:22:20 EDT |
| sase | [`3ba650a`](https://github.com/sase-org/sase/commit/3ba650a0d6f439462aa1ca8276f600b81f7a7b26) | feat: stop lifecycle agent renames (sase-2e.2) | [sase-2e.2](sase-2e.2.md) | 2026-05-08 20:38:02 EDT |
| sase-core | [`sase-core@ef7daa1`](https://github.com/sase-org/sase-core/commit/ef7daa130898824e62675bf69e84ec542548378e) | feat: stop cleanup planner rename intents (sase-2e.2) | [sase-2e.2](sase-2e.2.md) | 2026-05-08 20:38:21 EDT |
| sase | [`db506e9`](https://github.com/sase-org/sase/commit/db506e95b54db50032c9902651eda737bea02dc6) | feat: validate permanent agent names at launch (sase-2e.3) | [sase-2e.3](sase-2e.3.md) | 2026-05-08 20:53:09 EDT |
| sase | [`7a0723c`](https://github.com/sase-org/sase/commit/7a0723c4ef7a3ad626c1b3a5b876525d52d37741) | feat: migrate historical auto agent names (sase-2e.4) | [sase-2e.4](sase-2e.4.md) | 2026-05-08 21:07:03 EDT |
| sase | [`b71b5e1`](https://github.com/sase-org/sase/commit/b71b5e140154eb6878ce6321023a1fad9856dde7) | feat: add forced-reuse agent wipe semantics (sase-2e.5) | [sase-2e.5](sase-2e.5.md) | 2026-05-08 21:18:29 EDT |
| sase | [`4c5eb1e`](https://github.com/sase-org/sase/commit/4c5eb1e8c55b73600f6781be60aff902d258a8fb) | ref: remove legacy agent rename cleanup paths (sase-2e.6) | [sase-2e.6](sase-2e.6.md) | 2026-05-08 21:34:00 EDT |
| sase-core | [`sase-core@55bb09f`](https://github.com/sase-org/sase-core/commit/55bb09fe3b0dc38779c59f7722428eabf555cb31) | ref: remove cleanup rename wire fields (sase-2e.6) | [sase-2e.6](sase-2e.6.md) | 2026-05-08 21:34:17 EDT |
| sase | [`d051433`](https://github.com/sase-org/sase/commit/d051433259da0776e64feb7e55253d16a2cb3236) | chore: close permanent agent names epic (sase-2e) | [sase-2e](README.md) | 2026-05-08 21:39:44 EDT |
