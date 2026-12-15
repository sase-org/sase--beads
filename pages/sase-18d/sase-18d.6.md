# Bead: sase-18d.6 — End-to-end x regression coverage

[Bead Pages](../README.md) / [sase-18d](README.md) / sase-18d.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ra](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ra.md) · **Assignee:** `sase-18d.6` · **Size:** small
**Created:** 2026-09-24 16:28:36 EDT · **Closed:** 2026-09-24 21:50:37 EDT
**Plan:** [202609/x\_kill\_removal\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202609/x_kill_removal_reliability.md)

## Description

e2e-regression: drive the real Agents tab through Textual pilot against on-disk fixture agents with real process trees. Race an in-flight load, a fleet reprojection, and a live runner against x on a clan and on single rows. Assert the rows never reappear and every fixture process is dead.

## Notes

[2026-09-25T01:50:37Z · sase-18d.6] Verified existing tombstone, durable-termination, and member-scope regression coverage through the recorded test runner; confirmed this phase has no remaining epic-symbol entries.

## Dependencies

- **Depends on:** [sase-18d.5](sase-18d.5.md) ✓ · ⧖ 2026-09-24

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18d.7.land][1] | Resumed sase-18d land audit: need phase notes and PROPOSED FOLLOW-UPs | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18d.7.land/README.md

<!-- sase:referenced-by:end -->
