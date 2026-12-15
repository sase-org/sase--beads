# Bead: sase-tu — Short unasserted Event.wait ceilings in tests/ let fake blocked workers self-release under host load

[Bead Pages](../README.md) / sase-tu

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.8ptmrds1fsbc.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8ptmrds1fsbc.f1.md) · **Size:** large
**Created:** 2026-08-25 15:16:24 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-d1][1] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |
| related | [bead:sase-gs][2] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |
| related | [bead:sase-qp][3] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |
| related | [bead:sase-t7][4] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-d1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-gs/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qp/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t7/README.md

<!-- sase:links:end -->

## Description

Discovered while deflaking
`tests/ace/tui/widgets/test_prompt_format.py::test_newer_format_request_wins`
(see the tale plan `sase_plan_deflake_prompt_format_release_ceilings.md`). That node's
root cause was not its `wait_for` budget: it was a short, unasserted
`release_first.wait(timeout=2)` inside the test's own fake formatter. When that ceiling
expires, the worker the test still believes is blocked returns on its own, production
correctly applies its result as the current request, and every later assertion runs
against a source the widget no longer holds. The expected end state then becomes
unreachable, so the test fails no matter how generous its polling timeout is.

That is a shape, not a one-off. `grep -rn '\.wait(timeout=' tests/ --include=*.py`
finds 186 sites; filtering out `assert`-guarded waits and subprocess reaps leaves ~59
where a fake worker, lock holder, or thread is held open by a bare 1.0s-2.0s ceiling
that no assertion checks. Representative sites:

- `tests/ace/tui/test_y_keymap_non_blocking.py:105` (1.0s)
- `tests/ace/tui/test_agents_diff_badge_deferred.py:516` (1.0s)
- `tests/ace/tui/test_prompt_catalog.py:515` (1.0s)
- `tests/ace/tui/test_axe_force_refresh.py:265` (1.0s)
- `tests/ace/tui/test_agent_fold_persistence.py:274,302` (2s)
- `tests/ace/tui/test_monitor_reconcile_off_read_path.py:224` (2.0s)
- `tests/ace/tui/test_family_member_relaunch.py:235` (2s)
- `tests/ace/tui/test_agents_bead_warmup.py:593` (2.0s)
- `tests/test_config_reader_probe.py:102,130,162` (2.0s)
- `tests/test_axe_process_start.py:359,394` (2s)

The repo already owns the remedy and under-uses it: `tests/_load_tolerant.py` defines
`LOAD_TOLERANT_TIMEOUT = 60.0` and documents exactly this distinction — "These waits are
deadlock detectors, not speed assertions" — but only five test files import it.

Work: audit each of the ~59 sites, decide whether its ceiling is a deadlock detector or
a real assertion about elapsed time, convert the detectors to `LOAD_TOLERANT_TIMEOUT`
(asserting the wait actually returned, so a genuine wedge names itself instead of
silently changing the scenario), and leave alone the few that legitimately assert
timing. A site whose ceiling is load-bearing for the behavior under test should get a
comment saying so.

Not every site is wrong, so this is a judgment audit rather than a mechanical
substitution — hence the size.

---

\## Bug

- **Location:** `tests/ (~59 sites); remedy is tests/_load_tolerant.py::LOAD_TOLERANT_TIMEOUT`

Injecting 'await asyncio.sleep(2.2)' after each to_thread(<event>.wait, 1.0) handshake in a copy of tests/ace/tui/widgets/test_prompt_format.py fails 4 of its 12 tests (test_newer_format_request_wins, test_cursor_and_mode_changes_during_worker_are_preserved, test_edit_while_formatter_runs_is_responsive_and_discards_result, test_rebuilt_pane_discards_old_widget_result); raising the same file's release ceilings to LOAD_TOLERANT_TIMEOUT makes the identical injection pass 12/12. Under 'SASE_CONTENTION_REPEAT=3 just test-contention', the measured pre-release window for that node already stretches 3.4x (0.20s -> 0.687s peak over 60 instrumented runs).

Every affected node is a latent full-lane flake that fails in a way its own timeout cannot explain, so each one costs a fresh from-scratch investigation. Several already-filed flake beads share the shape (sase-d1, sase-gs, sase-qp, sase-t7).

## Lineage

```mermaid
flowchart TD
    n0["sase-tu: Short unasserted Event.wait ceilings in tests/ let fake blocked workers self-release under host load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1q2.6--1][1] | Check whether an existing flake task covers the formatter timing red | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q2.6.md

<!-- sase:referenced-by:end -->
