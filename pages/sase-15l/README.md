# Bead: sase-15l — test\_updates\_pane\_mixed\_core\_only\_success\_restarts\_once\_and\_receipts fails under a heavily loaded just check, passes in isolation

[Bead Pages](../README.md) / sase-15l

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-14n.land.md) · **Size:** large
**Created:** 2026-09-21 14:29:25 EDT · **Closed:** 2026-10-27 09:02:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-154][1] | Sibling plugins-browser pane test that also fails only under the parallel lane |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-154/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

---

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_sase_update_mixed.py::test_updates_pane_mixed_core_only_success_restarts_once_and_receipts`
- **Repro:** `.venv/bin/python -m pytest -q tests/ace/tui/test_plugins_browser_pane_sase_update_mixed.py`

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

## Notes

[2026-10-27T13:02:35Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_updates_pane_mixed_core_only_success_restarts_once_and_receipts has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-165.land` · 2026-09-22 12:37:52 EDT
> **Observed since:** 2026-09-22 12:10:31 EDT
>
> sase-165 land agent relaying sase-165.4 PROPOSED FOLLOW-UP #2: during sase-165.4's full-lane just check on 2026-09-22 (~13:50Z, heavily loaded athena) the plugins-browser 'sase_update_mixed' updates-pane test failed and then passed in isolation; tests/ace/tui/test_plugins_browser_pane_sase_update_mixed.py passes in isolation at master 8d1779a3e.

> **+1** by `sase-16j.land` · 2026-09-22 16:51:26 EDT
> **Observed since:** 2026-09-22 16:17:19 EDT
>
> Reproduced by sase-16j.land: failed in just test-scoped (45123 passed, 3 failed) on master 5950d069c + sase-16j landing fixes under load; passed when rerun in isolation. The diff under test touches only Agents-tab Enter code, unrelated to the plugins pane.

## Lineage

```mermaid
flowchart TD
    n0["sase-15l: test_updates_pane_mixed_core_only_success_restarts_once_and_receipts fails under a heavily loaded just check, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-91.test_stale_running_cleanup.0][1] | Sibling plugins-browser flake, check scope | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md

<!-- sase:referenced-by:end -->
