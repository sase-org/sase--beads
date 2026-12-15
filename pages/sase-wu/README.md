# Bead: sase-wu — test\_format\_agent\_option\_active\_family\_uses\_nested\_monitor\_runtime expects 2m/2m but nested monitor starters now make the family total 3m

[Bead Pages](../README.md) / sase-wu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-w8.4.land` · **Size:** small
**Created:** 2026-09-04 19:30:01 EDT · **Closed:** 2026-09-06 15:01:45 EDT

## Description

`test_format_agent_option_active_family_uses_nested_monitor_runtime` asserts the root
row's family runtime suffix renders `🏃‍♂️ 2m / 2m`, but it now renders `🏃‍♂️ 2m / 3m`.

Root cause: commit `2c8422053` ("fix(ace): count monitor starters in family runtime")
changed the family-total runtime computation in `src/sase/ace/tui/models/agent_time.py`
so a running nested monitor's own elapsed time counts toward the family total. In that
fixture the monitor starts at 09:03 and `now` is 09:05, so the family total is now 3m,
not 2m.

That commit updated its sibling assertions in
`tests/ace/tui/widgets/test_agent_list_runtime_compute.py` but missed
`tests/ace/tui/widgets/test_agent_list_runtime_rendering.py`, which had been split out of
the same original file by `f2f0bd977` ("test: split agent-list runtime rendering tests
under 500-line files"). The rendering test's expectation was left at the pre-change value.

Fix: decide whether `2m / 3m` is the intended family total for a running nested monitor
(it matches the intent of `2c8422053`) and update the assertion in
`tests/ace/tui/widgets/test_agent_list_runtime_rendering.py:254` — or, if the rendering
path should not count the monitor, fix `agent_time.py` instead.

Discovered while landing epic `sase-w8.4`; proposed by phase bead `sase-w8.4.1` note #2.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_list_runtime_rendering.py::test_format_agent_option_active_family_uses_nested_monitor_runtime`

Deterministic: the fixture pins start/run_start/stop and an explicit now=2026-07-19 09:05, so there is no clock or ordering nondeterminism. Reproduced on a clean master tree at c0b741c93 with a freshly reinstalled venv, serially with -p no:randomly, and independently reported by phase agent sase-w8.4.1 in a separate full-suite run. The 1m delta is exactly the running nested monitor's elapsed time that 2c8422053 started counting.

## +1 Evidence

> **+1** by `sase-wn.land` · 2026-09-05 18:05:47 EDT
> **Observed since:** 2026-09-05 17:39:38 EDT
>
> Independent observation while landing epic sase-wn: phase sase-wn.9 (note #2, 2026-09-04 17:21 EDT, before this task was filed) hit the same failure in its escalated full-suite run — expected runtime suffix '2m / 2m', got '2m / 3m' — after commit 2c8422053 changed family-total runtime. Additional evidence for triage: on current master (457041681) tests/ace/tui/widgets/test_agent_list_runtime_rendering.py:254 already asserts '2m / 3m' (updated by df465e063) and the node passes, so this task is likely resolvable as already-fixed on verification.

## Lineage

```mermaid
flowchart TD
    n0["sase-wu: test_format_agent_option_active_family_uses_nested_monitor_runtime expects 2m/2m but nested monitor starters now make the family total 3m [closed]"]
```
