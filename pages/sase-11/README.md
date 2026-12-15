# Bead: sase-11 — Make chop-launched agents visible and align pylimit split

[Bead Pages](../README.md) / sase-11

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-28 10:45:49 EDT · **Closed:** 2026-04-28 11:25:46 EDT
**Plan:** [202604/chop\_agent\_visibility\_and\_pylimit\_split.md](https://github.com/sase-org/sase--plans/blob/main/202604/chop_agent_visibility_and_pylimit_split.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/chop_agent_visibility_and_pylimit_split.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/chop_agent_visibility_and_pylimit_split.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-11.1](sase-11.1.md) | Phase 1: Normalize configured agent chop launch behavior | ✓ closed | small | 2026-04-28 | 0 | 1 |
| [sase-11.2](sase-11.2.md) | Phase 2: Rework #sase/pylimit\_split to launch detached split agents | ✓ closed | small | 2026-04-28 | 0 | 1 |
| [sase-11.3](sase-11.3.md) | Phase 3: Clean up athena config and retire the local pylimit script | ✓ closed | small | 2026-04-28 | 0 | 0 |
| [sase-11.4](sase-11.4.md) | Phase 4: Remove gate support from SASE core | ✓ closed | small | 2026-04-28 | 0 | 1 |
| [sase-11.5](sase-11.5.md) | Phase 5: End-to-end validation and handoff | ✓ closed | small | 2026-04-28 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-11: Make chop-launched agents visible and align pylimit split [closed]"]
    n1["sase-11.1: Phase 1: Normalize configured agent chop launch behavior [closed]"]
    n2["sase-11.2: Phase 2: Rework #sase/pylimit_split to launch detached split agents [closed]"]
    n3["sase-11.3: Phase 3: Clean up athena config and retire the local pylimit script [closed]"]
    n4["sase-11.4: Phase 4: Remove gate support from SASE core [closed]"]
    n5["sase-11.5: Phase 5: End-to-end validation and handoff [closed]"]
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
| sase | [`d140b43`](https://github.com/sase-org/sase/commit/d140b43a70992775304afc577f5ab30b2d13498e) | feat(axe): make configured agent chops visible by default (sase-11.1) | [sase-11.1](sase-11.1.md) | 2026-04-28 10:57:03 EDT |
| sase | [`25bf05d`](https://github.com/sase-org/sase/commit/25bf05d00c0fff3a3a3e9525bcb32c97f3b731ec) | feat(xprompt): launch pylimit split agents via detached %wait chain (sase-11.2) | [sase-11.2](sase-11.2.md) | 2026-04-28 11:08:46 EDT |
| sase | [`0d1f490`](https://github.com/sase-org/sase/commit/0d1f4909ebaea06e37ccc553c4188e61ad1aab2f) | feat(axe): remove gate support from chop config (sase-11.4) | [sase-11.4](sase-11.4.md) | 2026-04-28 11:17:40 EDT |
| sase | [`0a8cfcb`](https://github.com/sase-org/sase/commit/0a8cfcb642a25dca56e3b25ead1fae7ba965e2c0) | chore: close bead sase-11.5 (sase-11.5) | [sase-11.5](sase-11.5.md) | 2026-04-28 11:22:42 EDT |
