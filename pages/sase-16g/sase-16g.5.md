# Bead: sase-16g.5 — The CLI and the Services tab show the real failure states

[Bead Pages](../README.md) / [sase-16g](README.md) / sase-16g.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0pe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pe.md) · **Assignee:** `sase-16g.5` · **Size:** medium
**Created:** 2026-09-22 12:59:12 EDT
**Plan:** [202609/services\_p0\_supervision.md](https://github.com/sase-org/sase--plans/blob/main/202609/services_p0_supervision.md)

## Description

surfaces: replace the invented failed/error vocabulary with the wire states the core emits, render restart evidence and the host config error in the CLI tables and the Services tab, and make an unreadable snapshot read as unknown instead of healthy.

## Dependencies

- **Depends on:** [sase-16g.4](sase-16g.4.md) ✓ · ⧖ 2026-09-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-16g.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.5/README.md) | [sase-16g.5](sase-16g.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c1af4a8`](https://github.com/sase-org/sase/commit/c1af4a828178f0c820fe5ffa537e10b51184ca29) | feat(service): CLI and Services tab show real failure states | [sase-16g.5](sase-16g.5.md) | 2026-09-22 16:19:53 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16g.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16g.5/README.md

<!-- sase:referenced-by:end -->
