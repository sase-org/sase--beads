# Bead: sase-2p — PNG-only ACE visual snapshots

[Bead Pages](../README.md) / sase-2p

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-10 01:06:49 EDT · **Closed:** 2026-05-10 13:22:15 EDT
**Plan:** [202605/png\_only\_visual\_snapshots.md](https://github.com/sase-org/sase--plans/blob/main/202605/png_only_visual_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/png_only_visual_snapshots.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/png_only_visual_snapshots.md

<!-- sase:links:end -->

## Notes

[2026-05-10T05:06:49Z · bryanbugyi34@gmail.com] COMMIT: 3468afc4

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-2p.1](sase-2p.1.md) | Make The PNG Fixture The Only Public Visual Snapshot API | ✓ closed | small | 2026-05-10 | 0 | 1 |
| [sase-2p.2](sase-2p.2.md) | Convert The Existing Full-screen ACE Visual Cases To PNG | ✓ closed | small | 2026-05-10 | 0 | 1 |
| [sase-2p.3](sase-2p.3.md) | Remove The SVG Snapshot Implementation And Goldens | ✓ closed | small | 2026-05-10 | 0 | 1 |
| [sase-2p.4](sase-2p.4.md) | Update Commands, Docs, And CI Wording For PNG-only Visual Tests | ✓ closed | small | 2026-05-10 | 0 | 1 |
| [sase-2p.5](sase-2p.5.md) | Final Sweep And Integration | ✓ closed | small | 2026-05-10 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-2p: PNG-only ACE visual snapshots [closed]"]
    n1["sase-2p.1: Make The PNG Fixture The Only Public Visual Snapshot API [closed]"]
    n2["sase-2p.2: Convert The Existing Full-screen ACE Visual Cases To PNG [closed]"]
    n3["sase-2p.3: Remove The SVG Snapshot Implementation And Goldens [closed]"]
    n4["sase-2p.4: Update Commands, Docs, And CI Wording For PNG-only Visual Tests [closed]"]
    n5["sase-2p.5: Final Sweep And Integration [closed]"]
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
| sase | [`7568490`](https://github.com/sase-org/sase/commit/7568490b2ad69378d178c928aade137a068dee70) | chore: Add SDD prompt and plan for png\_only\_visual\_snapshots\_completion (sase-2p) | [sase-2p](README.md) | 2026-05-10 01:38:05 EDT |
| sase | [`47e8110`](https://github.com/sase-org/sase/commit/47e811072a507cc8f07f153150a41ad382f91d26) | feat: make AcePngSnapshotFixture the only public visual snapshot fixture (sase-2p.1) | [sase-2p.1](sase-2p.1.md) | 2026-05-10 12:57:07 EDT |
| sase | [`2d761cc`](https://github.com/sase-org/sase/commit/2d761cc833e3b0549cc46100af10202f1ff96329) | feat: convert full-screen ACE visual cases to PNG snapshots (sase-2p.2) | [sase-2p.2](sase-2p.2.md) | 2026-05-10 13:03:34 EDT |
| sase | [`427ebba`](https://github.com/sase-org/sase/commit/427ebba80c37aacb81f2533256c8661712e623bb) | chore: remove ACE SVG snapshot implementation and goldens (sase-2p.3) | [sase-2p.3](sase-2p.3.md) | 2026-05-10 13:08:31 EDT |
| sase | [`45a2417`](https://github.com/sase-org/sase/commit/45a24175a0fff25cfb1c17407b37747a70d9a594) | chore: align docs and commands wording with PNG-only visual tests (sase-2p.4) | [sase-2p.4](sase-2p.4.md) | 2026-05-10 13:12:56 EDT |
| sase | [`a9c8490`](https://github.com/sase-org/sase/commit/a9c8490497482fdc1c1bd2cae77ddb2476af392b) | chore: close bead sase-2p.5 after PNG-only visual snapshot final sweep (sase-2p.5) | [sase-2p.5](sase-2p.5.md) | 2026-05-10 13:17:06 EDT |
