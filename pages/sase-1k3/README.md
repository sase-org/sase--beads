# Bead: sase-1k3 — test\_supervisor\_sigterm\_records\_stop\_intent\_worker\_settles\_stop fails under the loaded check lane, passes in isolation

[Bead Pages](../README.md) / sase-1k3

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.3.1.land.md) · **Size:** large
**Created:** 2026-10-11 19:09:39 EDT · **Closed:** 2026-10-26 13:59:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18t][1] | Another sase tool settlement/stop test that fails only under the full lane; may share the tool-run store contention cause. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18t/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_settlement_retention.py::test_supervisor_sigterm_records_stop_intent_worker_settles_stop`
- **Repro:** `sase tool run check (full lane under host load)`

Failed once in sase tool run check 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 on 2026-10-11 during sase-1jm.3.1.3 work (host heavily loaded; phase touched unrelated Archive TUI code only), then passed when re-run in isolation on the same tree. Fail rate unknown (1 observed failure); not reproduced serially. Retrieve the failing output with: sase tool show 93bd8f2c4dbd8f2fac9c3ab4ab4cd306 -l

## Notes

[2026-10-26T17:59:50Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-18t. 10-16 failure is 'tool run store is busy: database is locked' from tests/tool/_settlement_helpers.py:128 get_run (plain tool_run_show), the same ToolRun store SQLite contention sase-18t tracks; one busy-tolerant read fix (as 0a1bdf5279 did for test_detach) covers both.

## +1 Evidence

> **+1** by `sase-1li.land` · 2026-10-16 18:17:08 EDT
> **Observed since:** 2026-10-16 18:06:27 EDT
>
> Relayed phase sase-1li.3 note #5 and check 08b068d595c66dc15469c69de3b1f275: test_supervisor_sigterm_records_stop_intent_worker_settles_stop failed with 'tool run store is busy: database is locked', touched=false, earlier first_seen. Exact node already tracked here; neighboring sase-18t is already linked. No fresh lander failure or isolated pass claimed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k3: test_supervisor_sigterm_records_stop_intent_worker_settles_stop fails under the loaded check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1le.20.1.21][1] | Confirm the existing tracker for supervisor SIGTERM test flakiness | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.21/README.md

<!-- sase:referenced-by:end -->
