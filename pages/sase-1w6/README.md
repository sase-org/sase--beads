# Bead: sase-1w6 — Suite-gate SIGKILL capacity test binds an overlong AF\_UNIX socket path

[Bead Pages](../README.md) / sase-1w6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.land.md) · **Size:** small
**Created:** 2026-12-01 16:58:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1i6][1] | The federation fix is a precedent for bounded Unix socket paths; this is a distinct suite-gate helper |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1i6/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1w3.1 note #2. ToolRun 8539fbb21e2974eeb8d879e4c4e88299 fails at tests/test_suite_gate_scaled_integration.py:225 coordinator.bind(str(socket_path)), before any capacity workload starts, with OSError: AF_UNIX path too long. Independently reproduced at 5c1291d83d with .venv/bin/python -m pytest -q tests/test_suite_gate_scaled_integration.py::test_scaled_suite_runs_share_capacity_and_release_after_sigkill under the inherited agent TMPDIR. socket_path = tmp_path.parent / sg-<pid>.sock still inherits the long agent/pytest root; relocating only one directory upward cannot enforce sun_path bounds. Use a private short temporary directory independent of the long pytest TMPDIR for this socket and clean it reliably, following the federation fix 45bcf6fe39. Retired/fixed task sase-cf concerns capacity timeouts after child completion and is not the same defect; closed sase-1i6 fixed different federation helpers and is related precedent. No causal active epic or duplicate found.

---

\## CI failure

- **Node:** `tests/test_suite_gate_scaled_integration.py::test_scaled_suite_runs_share_capacity_and_release_after_sigkill`

Phase check and an independent focused run both fail immediately at socket.bind because the pathname exceeds AF_UNIX limits; no timing or concurrency is involved.

## References

- file:explicit:3bc65282f02451a54bf8daa3

## Lineage

```mermaid
flowchart TD
    n0["sase-1w6: Suite-gate SIGKILL capacity test binds an overlong AF_UNIX socket path [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.final][1] | Adjudicating researcher disagreement: is reboot recovery owned by epic sase-1ra.11, and is sase-1w6 already claimed | 1 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
