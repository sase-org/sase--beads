# Bead: sase-l — Speed up just test

[Bead Pages](../README.md) / sase-l

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-23 20:32:39 EDT · **Closed:** 2026-04-23 21:08:54 EDT
**Plan:** [202604/test\_suite\_speedup.md](https://github.com/sase-org/sase--plans/blob/main/202604/test_suite_speedup.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/test_suite_speedup.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/test_suite_speedup.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-l.1](sase-l.1.md) | Phase 1 — Enable pytest-xdist by default | ✓ closed | small | 2026-04-23 | 0 | 1 |
| [sase-l.2](sase-l.2.md) | Phase 2 — Make coverage opt-in via just test-cov | ✓ closed | small | 2026-04-23 | 0 | 1 |
| [sase-l.3](sase-l.3.md) | Phase 3 — Fix slow tests in test\_agent\_launch\_repeat.py | ✓ closed | small | 2026-04-23 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-l: Speed up just test [closed]"]
    n1["sase-l.1: Phase 1 — Enable pytest-xdist by default [closed]"]
    n2["sase-l.2: Phase 2 — Make coverage opt-in via just test-cov [closed]"]
    n3["sase-l.3: Phase 3 — Fix slow tests in test_agent_launch_repeat.py [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`361257d`](https://github.com/sase-org/sase/commit/361257d743c50c0fc148d9951d0aa41e9c7aec91) | feat: Run \`just test\` in parallel by default via pytest-xdist (sase-l.1) | [sase-l.1](sase-l.1.md) | 2026-04-23 20:47:03 EDT |
| sase | [`a2bb0bc`](https://github.com/sase-org/sase/commit/a2bb0bc870076c0243ef8a90d5668df5bf94725b) | feat: Make coverage opt-in via \`just test-cov\` (sase-l.2) | [sase-l.2](sase-l.2.md) | 2026-04-23 20:55:43 EDT |
| sase | [`1927734`](https://github.com/sase-org/sase/commit/192773438e2a72cdcdb808672464f4ff7d1a6018) | feat: Zero the inter-spawn sleep in repeat-agent tests (sase-l.3) | [sase-l.3](sase-l.3.md) | 2026-04-23 21:07:34 EDT |
