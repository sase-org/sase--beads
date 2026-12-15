# Bead: sase-121 — test\_grouping\_cycle\_palette\_commands\_follow\_grouping\_capability fails under just check, passes in isolation

[Bead Pages](../README.md) / sase-121

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5l.test\_axe\_cli.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5l.test_axe_cli.0/README.md) · **Size:** small
**Created:** 2026-09-16 18:14:49 EDT

## Description

Discovered while running 'just check' after an unrelated tests/test_axe_cli.py split (no axe_cli references in the failing test file). The scoped run reported '1 failed, 42393 passed, 14 skipped' with the sole failure at tests/test_command_availability_scope.py::test_grouping_cycle_palette_commands_follow_grouping_capability. Re-running that node ID alone with 'pytest tests/test_command_availability_scope.py::test_grouping_cycle_palette_commands_follow_grouping_capability -q' passed cleanly on the same, unchanged tree. No investigation into root cause was done beyond confirming isolation reproduces green; likely test-order/state pollution from another module in the full suite run.

---

\## Flake report

- **Test:** `tests/test_command_availability_scope.py::test_grouping_cycle_palette_commands_follow_grouping_capability`
- **Repro:** `just check (full scoped run); isolated rerun: .venv/bin/python -m pytest tests/test_command_availability_scope.py::test_grouping_cycle_palette_commands_follow_grouping_capability -q`

Full 'just check' run: 1 failed, 42393 passed, 14 skipped -- the single failure was this test. Immediately re-ran the same node ID alone (no tree changes in between) and it passed in 1 run. Only one data point so far in each direction; have not yet bisected which other test(s) pollute state to trigger the failure.

## +1 Evidence

> **+1** by `0mi--6` · 2026-09-18 01:27:40 EDT
> **Observed since:** 2026-09-18 01:05:34 EDT
>
> Selection-health gate observation on 2026-09-18 while closing hold-launch work: just selection-health --fail-on-new-flake still reports this node over tests/reproducible_flake_baseline.txt after dirty-audit and fixed-at evidence are discounted. This is independent durable gate evidence, not a new focused reproduction; the baseline now references existing ready flake task sase-121.

## Lineage

```mermaid
flowchart TD
    n0["sase-121: test_grouping_cycle_palette_commands_follow_grouping_capability fails under just check, passes in isolation [ready]"]
```
