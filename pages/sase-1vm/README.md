# Bead: sase-1vm — test\_run\_host\_registers\_for\_its\_lifetime\_and\_removes\_on\_exit crashed its xdist worker under the loaded lane

[Bead Pages](../README.md) / sase-1vm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md) · **Size:** large
**Created:** 2026-11-26 19:16:27 EST

## Description

Found by the sase-1vd land agent while verifying the landing (qa_markdown and docs-only diff on master a29a587104).

In `sase tool run check` 8df1ff7a71078558549a3415646c1d1e, the scoped lane escalated to about 63.8k tests (load1 peak about 119, tree RSS peak 18.5 GiB). pytest-xdist reported `worker 'gw3' crashed while running 'tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit'`. The node passed in an isolated rerun on the unchanged tree.

A plausible mechanism, not yet confirmed: the test's `_stopper` thread runs `os.kill(os.getpid(), signal.SIGTERM)` in a `finally:` block. If `_wait_for(lambda: bool(_live_service_hosts()), timeout=10)` times out under load, or the signal arrives while `run_host` has no SIGTERM handler installed (before install or after restore), the default SIGTERM disposition kills the xdist worker itself. That matches a "worker crashed" report rather than an assertion failure. Confirm the mechanism before choosing a repair, for example by signalling only after registration was observed and while the host's handler is installed, or by delivering the stop through the host's own shutdown path.

---

\## Flake report

- **Test:** `tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit`
- **Repro:** `sase tool run check (scoped lane escalated to ~63.8k tests under heavy host load); isolated: .venv/bin/python -m pytest tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit`

1 loaded-lane failure (xdist worker gw3 crashed, ToolRun 8df1ff7a71078558549a3415646c1d1e, 2026-11-26) and 1 isolated pass on the same tree. Fail rate unknown; not reproduced serially.

## Notes

[2026-12-06T23:47:34Z · sase-1wq.land] LANDING TRIAGE from sase-1wq.2 note #1 (2026-12-06): that phase reported another loaded-lane worker crash in tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit and an isolated pass on the unchanged tree. Existing task sase-1vm already owns this exact node and remediation. This is forwarded phase evidence, not a new independent lander reproduction or +1; the original check already identified this owner. No duplicate task was created. Source review confirms the unconditionally SIGTERM-sending stopper is unchanged since 436e18d9c4 (tailnet-1e.6.1.1); the sase-1wq commits do not modify it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vm: test_run_host_registers_for_its_lifetime_and_removes_on_exit crashed its xdist worker under the loaded lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wq.2][1] | Check the candidate owner reported for the unrelated service-host registry test failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.2/README.md

<!-- sase:referenced-by:end -->
