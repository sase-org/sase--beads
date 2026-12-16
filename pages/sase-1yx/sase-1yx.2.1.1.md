# Bead: sase-1yx.2.1.1 — Re-arm dead epic waiters after a reboot

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.1` · **Size:** large
**Created:** 2026-12-15 16:01:35 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

rearm: a host-owned scheduler job relaunches, once per boot and per epic, the dead waiters of open epics whose runners died in a reboot, through the durable recovery submission, posting one notice per re-arm; names and phase rows survive.

## Dependencies

- **Blocks:** [sase-1yx.2.1.2](sase-1yx.2.1.2.md) ◐ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.1.1.md) | [sase-1yx.2.1.1](sase-1yx.2.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.2.1.5][1] | See sibling phase statuses | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md

<!-- sase:referenced-by:end -->
