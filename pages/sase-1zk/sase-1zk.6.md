# Bead: sase-1zk.6 — Service-host registry test never kills its xdist worker

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.6` · **Size:** small
**Created:** 2026-12-16 10:37:04 EST · **Closed:** 2026-12-16 17:09:26 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

worker-sigterm: fix sase-1vm so _stopper only signals an armed host and a timeout fails as a normal assertion; stress under -n 8.

## Notes

[2026-12-16T22:09:26Z · sase-1zk.6] Updated the service-host registry lifetime test to send SIGTERM only after host registration confirms startup; startup timeout now returns a main-thread assertion.  passed (including scoped tests); epic-symbol check found no leftovers.

[2026-12-16T22:09:37Z · sase-1zk.6] PROPOSED FOLLOW-UP: Investigate the later scoped-check UNKNOWN extractor_generic failure (exit 241) in tests/service/test_service_host_registry.py; an earlier full check run passed.

## Dependencies

- **Depends on:** [sase-1zk.5](sase-1zk.5.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.7](sase-1zk.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.6/README.md) | [sase-1zk.6](sase-1zk.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`94c3dad`](https://github.com/sase-org/sase/commit/94c3dad407773cc585fcc033d3d5c851e77d2b49) | test(service): guard host registry SIGTERM | [sase-1zk.6](sase-1zk.6.md) | 2026-12-16 17:11:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.6][1] | Need the phase scope, design file, and prior work notes before completing this phase | 1 |
| read-by | [agent:sase-1zk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->
