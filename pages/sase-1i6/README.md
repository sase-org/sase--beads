# Bead: sase-1i6 — Federation IPC tests fail because the AF\_UNIX socket path is too long

[Bead Pages](../README.md) / sase-1i6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1i4.land` · **Size:** small
**Created:** 2026-10-08 10:17:02 EDT · **Closed:** 2026-11-17 11:03:50 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i4][1] | Proposed by phase sase-1i4.1; reproduced at landing on a clean base |
| related | [bead:sase-1w6][2] | The federation fix is a precedent for bounded Unix socket paths; this is a distinct suite-gate helper |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w6/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_dispatch_federation.py::test_ipc_client_decodes_success_and_error_frames`

Both nodes fail deterministically, not intermittently. The helper thread at tests/test_dispatch_federation.py:632 calls server.bind on a pytest tmp socket and raises OSError: AF_UNIX path too long. The test then waits 1s for a ready Event that never sets (line 644). Pytest records the same OSError as an unhandled thread exception for both tests. The workspace path is long enough that the socket path exceeds the sun_path limit. A rerun was not a pass. The second node is tests/test_dispatch_federation.py::test_ipc_client_rejects_oversized_response. Proposed by phase sase-1i4.1. Not caused by the agent-scope reaper.

## Notes

[2026-11-17T16:03:50Z · 1dg] Backlog triage: fixed by 45bcf6fe39 (2026-11-04), which binds AF_UNIX sockets under /tmp; tests/test_dispatch_federation_ipc.py passes at HEAD from a long workspace path.

## Lineage

```mermaid
flowchart TD
    n0["sase-1i6: Federation IPC tests fail because the AF_UNIX socket path is too long [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.gem][1] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:sase-1i4.land][2] | Confirm the CI follow-up fields before marking it ready | 1 |
| read-by | [agent:sase-1ra.5][3] | need full notes design | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.5/README.md

<!-- sase:referenced-by:end -->
