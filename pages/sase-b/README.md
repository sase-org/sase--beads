# Bead: sase-b — Integrate ccommit into unified commit workflows

[Bead Pages](../README.md) / sase-b

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-03-24 12:30:31 EDT · **Closed:** 2026-03-24 14:20:28 EDT
**Plan:** [202603/migrate\_ccommit.md](https://github.com/sase-org/sase--plans/blob/main/202603/migrate_ccommit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202603/migrate_ccommit.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202603/migrate_ccommit.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-b.1](sase-b.1.md) | Add precommit\_command config field and sase\_hg\_fix script | ✓ closed | small | 2026-03-24 | 0 | 0 |
| [sase-b.2](sase-b.2.md) | Enhance CommitWorkflow and git VCS provider with ccommit features | ✓ closed | small | 2026-03-24 | 0 | 1 |
| [sase-b.3](sase-b.3.md) | Create sase\_git\_commit bash script with JSON logging | ✓ closed | small | 2026-03-24 | 0 | 0 |
| [sase-b.4](sase-b.4.md) | Update sase\_git\_commit and sase\_hg\_commit skills | ✓ closed | small | 2026-03-24 | 0 | 0 |
| [sase-b.5](sase-b.5.md) | Delete /commit skill and ccommit script | ✓ closed | small | 2026-03-24 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-b: Integrate ccommit into unified commit workflows [closed]"]
    n1["sase-b.1: Add precommit_command config field and sase_hg_fix script [closed]"]
    n2["sase-b.2: Enhance CommitWorkflow and git VCS provider with ccommit features [closed]"]
    n3["sase-b.3: Create sase_git_commit bash script with JSON logging [closed]"]
    n4["sase-b.4: Update sase_git_commit and sase_hg_commit skills [closed]"]
    n5["sase-b.5: Delete /commit skill and ccommit script [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c27e8ee`](https://github.com/sase-org/sase/commit/c27e8ee8c94ce3fc6b10c79867154c4495db193f) | feat: Add precommit, merge, push retry, bead lifecycle, and SASE\_PLAN to commit workflow (sase-b.2) | [sase-b.2](sase-b.2.md) | 2026-03-24 13:16:57 EDT |
| sase | [`4dc033b`](https://github.com/sase-org/sase/commit/4dc033b53ab335bb32ee74de23533534504a94e4) | chore: Remove ccommit references and use sase commit (sase-b.5) | [sase-b.5](sase-b.5.md) | 2026-03-24 14:14:52 EDT |
