# Bead: sase-18u — test\_home\_digits\_stop\_at\_seven times out in WaitForScreenTimeout under the full lane, passes in isolation

[Bead Pages](../README.md) / sase-18u

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18f.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md) · **Size:** large
**Created:** 2026-09-25 00:36:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qo][1] | Same WaitForScreenTimeout-under-full-lane-load failure signature on a different TUI pilot node; no root cause isolated there either |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qo/README.md

<!-- sase:links:end -->

## Description

Load-sensitive Textual pilot wait in tests/ace/tui/test_config_hub_pane_navigation.py; see the flake report.

---

\## Flake report

- **Test:** `tests/ace/tui/test_config_hub_pane_navigation.py::test_home_digits_stop_at_seven`
- **Repro:** `sase tool run check (escalated full lane)`

Found by the sase-18f land agent. `sase tool run check` 75a50498a073b91294abbb51b7db5b07 (master ae34dba20 plus the sase-18f landing diff) escalated to the full test lane: 2 failed, 47233 passed. This node took 47.61s and failed with `textual.pilot.WaitForScreenTimeout: Timed out while waiting for widgets to process pending messages.` It then passed 3/3 in isolation on the unchanged tree (well under 10s per run). Fail rate: 1/1 full lane, 0/3 serial. Load-sensitive Textual pilot wait; root cause not isolated.

## Lineage

```mermaid
flowchart TD
    n0["sase-18u: test_home_digits_stop_at_seven times out in WaitForScreenTimeout under the full lane, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18f.land][1] | Check status and links after timed-out batch | 1 |
| read-by | [agent:toobig-91.test_stale_running_cleanup.0][2] | Check whether WaitForScreenTimeout flake bead names a shared root cause that covers AcePage startup | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md

<!-- sase:referenced-by:end -->
