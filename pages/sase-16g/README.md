# Bead: sase-16g — Service supervision P0: honest restarts, loud failures, safe config and environment

[Bead Pages](../README.md) / sase-16g

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pe.md) · **Assignee:** `sase-16g.land`
**Created:** 2026-09-22 12:59:04 EDT
**Plan:** [202609/services\_p0\_supervision.md](https://github.com/sase-org/sase--plans/blob/main/202609/services_p0_supervision.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/services_p0_supervision.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/services_p0_supervision.md

<!-- sase:links:end -->

## Description

The service host obeys its own restart decisions, an explicit restart is a confirmed transition with a new pid, every failure is visible in a notification, the CLI, and the Services tab, a broken config layer never silently stops a proc, and `sase service init` cannot freeze an agent shell's feature flags into the 24/7 host.

## Notes

[2026-09-22T20:49:53Z · sase-16j.land] DISCOVERED ISSUE: just check fails at lint (symvision) on master 5950d069c: 'Unused public functions/classes: agent_env_refusal_reason in src/sase/service/platform.py'. Introduced by 2ce4998e9 (sase-16g.6); it is used only in-file (platform.py:272), re-exported via __all__, and imported by tests/service/test_service_platform_init.py, so symvision wants it privatized (or its test to go through the public caller). Reported by sase-16j.1 and sase-16j.3 PROPOSED FOLLOW-UPs; reproduced by sase-16j.land.

[2026-09-22T20:50:23Z · sase-16j.land] DISCOVERED ISSUE: just check fails at lint (toobig) on master 5950d069c: 'VIOLATION: tests/service/test_service_host_scenarios.py has 1242 lines (limit: 1000)'. The file grew through 00106bbef (sase-16g.2), 5374c03ab (sase-16g.3), and 716c77dce (sase-16g.4); it needs splitting before this epic lands. Found by sase-16j.land running just check's post-symvision gates.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-16g.1](sase-16g.1.md) | Core restart, request, and config-layer semantics | ✓ closed | medium | 2026-09-22 | 0 | 0 |
| [sase-16g.2](sase-16g.2.md) | Restart is a confirmed transition | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16g.3](sase-16g.3.md) | Last-known-good config keeps the host supervising | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16g.4](sase-16g.4.md) | The host honors give\_up and says so | ✓ closed | medium | 2026-09-22 | 1 | 1 |
| [sase-16g.5](sase-16g.5.md) | The CLI and the Services tab show the real failure states | ◐ in_progress | medium | 2026-09-22 | 1 | 1 |
| [sase-16g.6](sase-16g.6.md) | The captured service environment is context-safe | ✓ closed | medium | 2026-09-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-16g: Service supervision P0: honest restarts, loud failures, safe config and environment [in_progress]"]
    n1["sase-16g.1: Core restart, request, and config-layer semantics [closed]"]
    n2["sase-16g.2: Restart is a confirmed transition [closed]"]
    n3["sase-16g.3: Last-known-good config keeps the host supervising [closed]"]
    n4["sase-16g.4: The host honors give_up and says so [closed]"]
    n5["sase-16g.5: The CLI and the Services tab show the real failure states [in_progress]"]
    n6["sase-16g.6: The captured service environment is context-safe [closed]"]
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
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-16g.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.2/README.md) | [sase-16g.2](sase-16g.2.md) | 1 |
| [bbugyi200.athena.sase-16g.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.3/README.md) | [sase-16g.3](sase-16g.3.md) | 1 |
| [bbugyi200.athena.sase-16g.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.4/README.md) | [sase-16g.4](sase-16g.4.md) | 1 |
| [bbugyi200.athena.sase-16g.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.5/README.md) | [sase-16g.5](sase-16g.5.md) | 1 |
| [bbugyi200.athena.sase-16g.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.6/README.md) | [sase-16g.6](sase-16g.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2ce4998`](https://github.com/sase-org/sase/commit/2ce4998e9a164ccc6230df199e4e6b8ee4e7d809) | feat(service): make captured service environment context-safe | [sase-16g.6](sase-16g.6.md) | 2026-09-22 13:21:52 EDT |
| sase | [`00106bb`](https://github.com/sase-org/sase/commit/00106bbef8f03681669461e543f614afd8e43f0c) | feat(service): restarts are confirmed generation transitions with honest CLI outcomes | [sase-16g.2](sase-16g.2.md) | 2026-09-22 14:26:56 EDT |
| sase | [`5374c03`](https://github.com/sase-org/sase/commit/5374c03ab7b55c3843feef112df9c407495d941a) | feat(service): last-known-good config keeps the host supervising | [sase-16g.3](sase-16g.3.md) | 2026-09-22 14:59:40 EDT |
| sase | [`716c77d`](https://github.com/sase-org/sase/commit/716c77dce324cb2ef6f36990efaf8a0a416c397b) | feat(service): honor give\_up with parked records and loud failure notifications | [sase-16g.4](sase-16g.4.md) | 2026-09-22 15:37:16 EDT |
| sase | [`c1af4a8`](https://github.com/sase-org/sase/commit/c1af4a828178f0c820fe5ffa537e10b51184ca29) | feat(service): CLI and Services tab show real failure states | [sase-16g.5](sase-16g.5.md) | 2026-09-22 16:19:53 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16g.2][1] | Need epic scope for phase work | 1 |
| read-by | [agent:sase-16j.land][2] | Check whether agent_env_refusal_reason symvision and toobig test_service_host_scenarios issues are already recorded on the causal epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16j.land/README.md

<!-- sase:referenced-by:end -->
