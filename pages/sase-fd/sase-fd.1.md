# Bead: sase-fd.1 — Deterministic contention model and reproduction lane

[Bead Pages](../README.md) / [sase-fd](README.md) / sase-fd.1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tg](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tg/README.md) · **Assignee:** `sase-fd.1` · **Size:** medium
**Created:** 2026-08-05 18:13:57 EDT · **Closed:** 2026-08-05 18:40:39 EDT
**Plan:** [202608/parallel\_suite\_contention\_reliability.md](https://github.com/sase-org/sase--plans/blob/main/202608/parallel_suite_contention_reliability.md)

## Description

harness: add the committed pytest contention model that pins Textual's process_time idle probe and delays off-loop work, expose it through a run_pytest mode plus a Justfile recipe, and record the pre-fix baseline of failing nodes.

## Dependencies

- **Blocks:** [sase-fd.2](sase-fd.2.md) ✓ · ⧖ 2026-08-05
- **Blocks:** [sase-fd.5](sase-fd.5.md) ✓ · ⧖ 2026-08-05
