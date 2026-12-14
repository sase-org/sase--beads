# Bead: sase-1xx — Run one prompt in several projects with side-by-side tags (+bob-cli +sase)

[Bead Pages](../README.md) / sase-1xx

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.land`
**Created:** 2026-12-13 19:18:36 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/multi_project_tags.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md

<!-- sase:links:end -->

## Description

Typing project tags side by side at the start of a prompt (`+bob-cli +sase do x`) runs the whole prompt once in each project, with readable agent names, the true agent count shown before launch, and clear errors for typos. In the composer, Ctrl+F still replaces the project, and one new key adds a project or model instead.

## Notes

[2026-12-14T12:31:03Z · 1mj.f0] DISCOVERED ISSUE: since a7e4255880 (sase-1xx.6), an approved agent request that combines %dispatch:<machine> with a fan-out, such as '%dispatch:apollo %{%m:opus | %m:sonnet} do x', gets no typed plan and goes to the ordinary launcher. No code there reads the dispatch target, so the agents would run on this machine. Verified on a7e4255880 by planning that prompt: 2 slots, no typed plan. Tale plan fix_agent_launched_swarms (awaiting approval) refuses such a request up front, so no separate fix is needed here unless that plan is rejected.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1xx.1](sase-1xx.1.md) | Name fan-out agents by project | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [sase-1xx.2](sase-1xx.2.md) | Cluster rule in sase-core | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [sase-1xx.3](sase-1xx.3.md) | Split by project before swarms, repeats, and typed units | ✓ closed | medium | 2026-12-13 | 1 | 2 |
| [sase-1xx.4](sase-1xx.4.md) | Add mode for project and model completion in sase-core | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [sase-1xx.5](sase-1xx.5.md) | History, recents, cycling, and prefix writers understand clusters | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [sase-1xx.6](sase-1xx.6.md) | Show the true agent count before launch | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [sase-1xx.7](sase-1xx.7.md) | Turn the syntax on | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [sase-1xx.8](sase-1xx.8.md) | Add key in the composer | ✓ closed | medium | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1xx: Run one prompt in several projects with side-by-side tags (+bob-cli +sase) [in_progress]"]
    n1["sase-1xx.1: Name fan-out agents by project [closed]"]
    n2["sase-1xx.2: Cluster rule in sase-core [closed]"]
    n3["sase-1xx.3: Split by project before swarms, repeats, and typed units [closed]"]
    n4["sase-1xx.4: Add mode for project and model completion in sase-core [closed]"]
    n5["sase-1xx.5: History, recents, cycling, and prefix writers understand clusters [closed]"]
    n6["sase-1xx.6: Show the true agent count before launch [closed]"]
    n7["sase-1xx.7: Turn the syntax on [closed]"]
    n8["sase-1xx.8: Add key in the composer [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n6
    n3 -.-> n7
    n4 -.-> n8
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.1/README.md) | [sase-1xx.1](sase-1xx.1.md) | 1 |
| [bbugyi200.athena.sase-1xx.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.2/README.md) | [sase-1xx.2](sase-1xx.2.md) | 1 |
| [bbugyi200.athena.sase-1xx.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md) | [sase-1xx.3](sase-1xx.3.md) | 2 |
| [bbugyi200.athena.sase-1xx.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.4/README.md) | [sase-1xx.4](sase-1xx.4.md) | 1 |
| [bbugyi200.athena.sase-1xx.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md) | [sase-1xx.5](sase-1xx.5.md) | 1 |
| [bbugyi200.athena.sase-1xx.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md) | [sase-1xx.6](sase-1xx.6.md) | 1 |
| [bbugyi200.athena.sase-1xx.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.7/README.md) | [sase-1xx.7](sase-1xx.7.md) | 1 |
| [bbugyi200.athena.sase-1xx.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.8/README.md) | [sase-1xx.8](sase-1xx.8.md) | 1 |
| [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.land/README.md) | [sase-1xx](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cbbcdae`](https://github.com/sase-org/sase/commit/cbbcdae59a5a7d5e5856f97aff743c9baff36ebe) | feat(macro): name project fan-out agents by project | [sase-1xx.1](sase-1xx.1.md) | 2026-12-13 19:42:12 EST |
| sase-core | [`sase-core@e3f4506`](https://github.com/sase-org/sase-core/commit/e3f4506ecc2247cef7d56e2b9609354918b037b7) | feat(project-tag): find and rewrite side-by-side project tag clusters | [sase-1xx.2](sase-1xx.2.md) | 2026-12-13 20:49:24 EST |
| sase-core | [`sase-core@2b9ce5e`](https://github.com/sase-org/sase-core/commit/2b9ce5effaf261d35e2a8d9bd7c939989eeabf1a) | fix(agent-launch): give each typed proc unit its own project | [sase-1xx.3](sase-1xx.3.md) | 2026-12-13 21:20:15 EST |
| sase | [`cb14d73`](https://github.com/sase-org/sase/commit/cb14d73d62852cf8662bfccf6f6089c73e76feee) | feat(launch): run swarms, repeats, and typed units once per project | [sase-1xx.3](sase-1xx.3.md) | 2026-12-13 21:21:50 EST |
| sase-core | [`sase-core@ca87db4`](https://github.com/sase-org/sase-core/commit/ca87db4887bc8b598988fe5859877b02eb343239) | feat(completion): add an Add mode to project and model accepts | [sase-1xx.4](sase-1xx.4.md) | 2026-12-13 21:54:10 EST |
| sase | [`84fe328`](https://github.com/sase-org/sase/commit/84fe3284073571a66ffa5148b86a890897e57ed3) | feat(project-tags): treat side-by-side tags as one unit outside launch | [sase-1xx.5](sase-1xx.5.md) | 2026-12-14 00:04:51 EST |
| sase | [`a7e4255`](https://github.com/sase-org/sase/commit/a7e4255880cf313526e9ddd066637b31cd816a9f) | feat(launch): show the true agent count before launch | [sase-1xx.6](sase-1xx.6.md) | 2026-12-14 00:19:00 EST |
| sase | [`3fd4a79`](https://github.com/sase-org/sase/commit/3fd4a7907a32988675c8b505575111e7db860353) | feat(project-tags): enable clustered project launches | [sase-1xx.7](sase-1xx.7.md) | 2026-12-14 07:52:44 EST |
| sase | [`370040e`](https://github.com/sase-org/sase/commit/370040eb2617e6f5ecd9d9c74651a1e052dca310) | feat(prompt): add a key that adds a project or model instead of replacing | [sase-1xx.8](sase-1xx.8.md) | 2026-12-14 09:22:17 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.2][1] | Check sibling phase state and epic notes | 1 |
| read-by | [agent:sase-1xx.3][2] | Epic notes and phase statuses | 1 |
| read-by | [agent:sase-1xx.4][3] | Need sibling status and notes | 1 |
| read-by | [agent:sase-1xx.5][4] | Parent epic context and sibling phases | 1 |
| read-by | [agent:sase-1xx.6][5] | Need parent epic status and notes for phase counts | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
