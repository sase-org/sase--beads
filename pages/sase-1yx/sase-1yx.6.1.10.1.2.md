# Bead: sase-1yx.6.1.10.1.2 — Grant claimed requests and reconcile launch proof

[Bead Pages](../README.md) / [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) / sase-1yx.6.1.10.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.md) · **Assignee:** `sase-1yx.6.1.10.1.2` · **Size:** medium
**Created:** 2026-12-16 21:50:41 EST · **Closed:** 2026-12-16 23:01:58 EST
**Plan:** [202612/bob\_dispatch\_authority.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_dispatch_authority.md)

## Description

grant-harvest: route approved claims through core, refuse legacy gate commands, and reconcile holds, launch proof, revocation and triage across restarts without changing legacy harvest.

## Notes

[2026-12-17T04:01:58Z · sase-1yx.6.1.10.1.2] Approved mode grants claimed generations with crash-safe intent and never creates a gate or submits; Launch/Drop replay exits 0 with the exact refused JSON. Harvest reconciles waiting grants (admit/defer/hold, unproven reservation, live and in_progress proof, closed-task withdraw, 24h revoke, reservation-blocked revoke, released no-resubmit) without changing legacy launching harvest. 26 grant-harvest tests plus launch_gate/harvest/ledger/tick regressions; sase tool run check 34ab51a75c902c6eef9bab0af0fc18d1 green.

## Dependencies

- **Depends on:** [sase-1yx.6.1.10.1.1](sase-1yx.6.1.10.1.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.10.1.3](sase-1yx.6.1.10.1.3.md) ◐ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.10.1.4](sase-1yx.6.1.10.1.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.10.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.2/README.md) | [sase-1yx.6.1.10.1.2](sase-1yx.6.1.10.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@32ebd0f`](https://github.com/bobs-org/sase-bob/commit/32ebd0f3494bf4ab36b27b3d0e1c80db142380b9) | feat(dispatch): grant claimed requests and harvest launch proof | [sase-1yx.6.1.10.1.2](sase-1yx.6.1.10.1.2.md) | 2026-12-16 23:03:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.10.1.2][1] | Need current status and notes before closing grant-harvest | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.2/README.md

<!-- sase:referenced-by:end -->
