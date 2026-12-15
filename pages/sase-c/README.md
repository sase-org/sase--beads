# Bead: sase-c — VCS-agnostic abandon\_change hook

[Bead Pages](../README.md) / sase-c

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-03-25 19:09:01 EDT · **Closed:** 2026-03-25 19:33:04 EDT
**Plan:** [202603/vcs\_abandon\_change.md](https://github.com/sase-org/sase--plans/blob/main/202603/vcs_abandon_change.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202603/vcs_abandon_change.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202603/vcs_abandon_change.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-c.1](sase-c.1.md) | Core hook infrastructure | ✓ closed | small | 2026-03-25 | 0 | 1 |
| [sase-c.2](sase-c.2.md) | GitHub implementation | ✓ closed | small | 2026-03-25 | 0 | 0 |
| [sase-c.3](sase-c.3.md) | Google implementation | ✓ closed | small | 2026-03-25 | 0 | 0 |
| [sase-c.4](sase-c.4.md) | Bare git default | ✓ closed | small | 2026-03-25 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-c: VCS-agnostic abandon_change hook [closed]"]
    n1["sase-c.1: Core hook infrastructure [closed]"]
    n2["sase-c.2: GitHub implementation [closed]"]
    n3["sase-c.3: Google implementation [closed]"]
    n4["sase-c.4: Bare git default [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ee3eaca`](https://github.com/sase-org/sase/commit/ee3eacae1ad1547376af509bf8d37b2504735dc7) | feat: Add vcs\_abandon\_change hook infrastructure for closing remote changes during revert/archive (sase-c.1) | [sase-c.1](sase-c.1.md) | 2026-03-25 19:19:14 EDT |
