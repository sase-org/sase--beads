# Bead: sase-2j — Pyvision External Repository References

[Bead Pages](../README.md) / sase-2j

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-09 18:17:44 EDT · **Closed:** 2026-05-09 18:54:14 EDT
**Plan:** [202605/pyvision\_external\_repos.md](https://github.com/sase-org/sase--plans/blob/main/202605/pyvision_external_repos.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/pyvision_external_repos.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/pyvision_external_repos.md

<!-- sase:links:end -->

## Notes

[2026-05-09T22:17:44Z · bryanbugyi34@gmail.com] COMMIT: 3022533d

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-2j.1](sase-2j.1.md) | Phase 1: Implement External-Repo URI Support in Chezmoi Pyvision | ✓ closed | small | 2026-05-09 | 0 | 1 |
| [sase-2j.2](sase-2j.2.md) | Phase 2: Harden Public API Surface Modeling | ✓ closed | small | 2026-05-09 | 0 | 1 |
| [sase-2j.3](sase-2j.3.md) | Phase 3: Vendor Pyvision Into SASE and Replace Pragmas | ✓ closed | small | 2026-05-09 | 0 | 1 |
| [sase-2j.4](sase-2j.4.md) | Phase 4: External Repo Contract Sweep | ✓ closed | small | 2026-05-09 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-2j: Pyvision External Repository References [closed]"]
    n1["sase-2j.1: Phase 1: Implement External-Repo URI Support in Chezmoi Pyvision [closed]"]
    n2["sase-2j.2: Phase 2: Harden Public API Surface Modeling [closed]"]
    n3["sase-2j.3: Phase 3: Vendor Pyvision Into SASE and Replace Pragmas [closed]"]
    n4["sase-2j.4: Phase 4: External Repo Contract Sweep [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2fcd924`](https://github.com/sase-org/sase/commit/2fcd924c1f9579198b437adb9ec63af002adbea4) | chore: close pyvision external repo phase bead (sase-2j.1) | [sase-2j.1](sase-2j.1.md) | 2026-05-09 18:26:30 EDT |
| sase | [`227012c`](https://github.com/sase-org/sase/commit/227012cfe7a55d12e9c898337a922e45f508a950) | chore: close pyvision API modeling phase bead (sase-2j.2) | [sase-2j.2](sase-2j.2.md) | 2026-05-09 18:32:07 EDT |
| sase | [`6cad00f`](https://github.com/sase-org/sase/commit/6cad00fd570ed108d187abac892e420f92bdfb11) | feat: replace pyvision public API whitelist (sase-2j.3) | [sase-2j.3](sase-2j.3.md) | 2026-05-09 18:43:25 EDT |
| sase | [`7901c9d`](https://github.com/sase-org/sase/commit/7901c9d93491fa2bba6b2fd1ec30afd38d1132d2) | chore: close pyvision external repo epic (sase-2j) | [sase-2j](README.md) | 2026-05-09 18:54:27 EDT |
