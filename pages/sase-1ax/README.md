# Bead: sase-1ax — test\_status\_check\_is\_user\_triggered\_and\_records\_observation flakes under the full parallel lane with KeyError 'apollo'

[Bead Pages](../README.md) / sase-1ax

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1aq.10.7.5.land` · **Size:** large
**Created:** 2026-09-27 02:08:07 EDT

## Description

Intermittent KeyError in the Machines pane status-check test under full-lane load; see the flake report body.

---

\## Flake report

- **Test:** `tests/ace/tui/test_machines_pane.py::test_status_check_is_user_triggered_and_records_observation`
- **Repro:** `sase tool run check (full parallel lane)`

Proposed by phase bead sase-1aq.10.7.5.5 (note #4, 2026-09-27); originally sase-xe.16.11.7 note #3. It failed once under full-parallel-lane load with `KeyError: 'apollo'` and passed 3/3 in isolation. The candidate cause is a race between `_checking_alias` and `_statuses` in src/sase/ace/tui/modals/machines_pane.py: the status map is read for an alias whose check has not recorded an entry yet. Not reproduced in this landing's `sase tool run -k check` (run 109aa65ee68b1d6365d33d297620dfab), so the fail rate is low (about 1 in 4 or fewer observed runs).

## +1 Evidence

> **+1** by `sase-1ok.land` · 2026-10-26 22:04:20 EDT
> **Observed since:** 2026-10-26 21:53:39 EDT
>
> Relayed phase evidence from sase-1ok.3 note #1: tests/ace/tui/test_machines_pane.py::test_status_check_is_user_triggered_and_records_observation timed out under the full lane in ToolRun c6ba95cd7ec6d1eb0b97d35ed34ec705, classified FLAKY. Same exact load-sensitive status-check node already tracked here; the phase changed bead CLI guards and prompts, not Machines pane behavior. No new task or fresh lander reproduction claimed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ax: test_status_check_is_user_triggered_and_records_observation flakes under the full parallel lane with KeyError 'apollo' [ready]"]
```
