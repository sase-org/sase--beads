# Bead: sase-1wp.2 — Rust reconcile outcome for a vacated successor

[Bead Pages](../README.md) / [sase-1wp](README.md) / sase-1wp.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kh.md) · **Assignee:** `sase-1wp.2` · **Size:** small
**Created:** 2026-12-06 08:40:52 EST · **Closed:** 2026-12-06 09:00:25 EST
**Plan:** [202612/hijack\_recovery\_ack\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202612/hijack_recovery_ack_timeout.md)

## Description

core-vacated: add a `vacated` successor observation kind that `hijack_recovery_reconcile` turns into return_to_held after the existing resolver-dead and min-age gates.

## Notes

[2026-12-06T14:00:25Z · sase-1wp.2--1] vacated successor kind implemented in sase-core (wire.rs constant, reconcile.rs arm + name_only exemption, 4 core tests + binding round-trip); targeted reconcile tests 16/16 pass, just fmt clean, sase tool run check green exit 0

## Dependencies

- **Blocks:** [sase-1wp.3](sase-1wp.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wp.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.2.md) | [sase-1wp.2](sase-1wp.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@1958d25`](https://github.com/sase-org/sase-core/commit/1958d256e923a12512d1638fe47be33b0c537c1c) | feat(agent-hijack): add vacated successor kind returning to held | [sase-1wp.2](sase-1wp.2.md) | 2026-12-06 09:01:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wp.2--1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wp.2.md

<!-- sase:referenced-by:end -->
