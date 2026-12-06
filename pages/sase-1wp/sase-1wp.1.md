# Bead: sase-1wp.1 — Liveness-aware successor confirmation in the recovery executor

[Bead Pages](../README.md) / [sase-1wp](README.md) / sase-1wp.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kh.md) · **Assignee:** `sase-1wp.1` · **Size:** medium
**Created:** 2026-12-06 08:40:51 EST · **Closed:** 2026-12-06 09:05:38 EST
**Plan:** [202612/hijack\_recovery\_ack\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md)

## Description

ack-wait: wait for the bootstrap ack while the successor lives, retain instead of killing a live pre-ack successor, persist successor evidence right after spawn, and verify death of the resolver's own zombie child.

## Notes

[2026-12-06T14:05:38Z · sase-1wp.1] ack-wait done (ack_wait_ceiling=s180): confirm persists successor pid/token/artifacts via record_launch before waiting; wait returns ack/exited/deadline with successor_alive seam and zombie-aware row+token checks; live pre-ack successor at ceiling retains as non-error queued/ack_pending instead of rollback; default terminator reaps the resolver's child and verifies death from reaped/row state, keeping identity_missing/pid_recycled guards. 11 new tests in tests/test_agent_hijack_recovery_ack_wait.py pass; neighboring recover/reconcile/e2e suites pass; sase tool run check verdict pass.

## Dependencies

- **Blocks:** [sase-1wp.3](sase-1wp.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wp.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md) | [sase-1wp.1](sase-1wp.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`eba5c78`](https://github.com/sase-org/sase/commit/eba5c7852a69111c0d243905e7515b618b6abd77) | feat(hijack): add liveness-aware successor ack-wait with retain on ceiling | [sase-1wp.1](sase-1wp.1.md) | 2026-12-06 09:06:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wp.1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wp.1/README.md

<!-- sase:referenced-by:end -->
