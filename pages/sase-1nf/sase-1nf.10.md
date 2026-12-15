# Bead: sase-1nf.10 — Fix the measured publication failure causes

[Bead Pages](../README.md) / [sase-1nf](README.md) / sase-1nf.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12i](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.12i.md) · **Assignee:** `sase-1nf.10` · **Size:** large
**Created:** 2026-10-20 13:36:15 EDT
**Plan:** [202610/athena\_apollo\_audit\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202610/athena_apollo_audit_fixes.md)

## Description

pub-fix: plan from the measurement report, then stop repo-wide failures from charging every request's attempt budget, harden the drain timeout, bound the measured per-drain cost, resolve the stale-commit conflicts, and add a bounded retry selector.

## Dependencies

- **Blocks:** [sase-1nf.11](sase-1nf.11.md) ◐ · ⧖ 2026-10-20
- **Depends on:** [sase-1nf.9](sase-1nf.9.md) ✓ · ⧖ 2026-10-20

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Research: find which stranded beads block the WAITING sase-1nv/sase-1nf landers since Nov 1 | 1 |
| read-by | [agent:18b--code][2] | Check whether the active publication fix work owns the protection-ledger regression | 1 |
| read-by | [agent:research.5h.cld][3] | see whether the in-progress publication fix phase already covers commit-stage latency | 1 |
| read-by | [agent:sase-1nf.10.1.6][4] | Need parent scopes and epic decisions for this phase | 1 |
| read-by | [agent:sase-1nf.9--2][5] | Check whether pub-fix phase will consume pub-measure instrumentation symbols | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18b.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5h.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.10.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.9.md

<!-- sase:referenced-by:end -->
