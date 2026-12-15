# Bead: sase-xb — test\_timed\_out\_summary\_script\_exits\_on\_sigterm\_without\_sigkill asserts elapsed \< 2.0 against its own 2.0s SIGKILL grace, so it has no headroom under the full parallel lane

[Bead Pages](../README.md) / sase-xb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-x7.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-x7.2.1.land.md) · **Size:** medium
**Created:** 2026-09-06 00:10:49 EDT · **Closed:** 2026-10-26 13:57:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-uz][1] | same root cause class: a test asserting a fixed absolute wall-clock ceiling that host contention can exceed |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uz/README.md

<!-- sase:links:end -->

## Description

Discovered while landing epic sase-x7.2.1 (temporary offline migration kit). Reported as
a PROPOSED FOLLOW-UP by phase agent sase-x7.2.1.2 on 2026-09-05, whose diff touched only
`src/sase/migration_kit/`, `src/sase/main/parser_migrate.py`,
`src/sase/main/migrate_handler.py` and their tests -- nothing under `src/sase/axe/`.

The test drives a real Python subprocess through the clan-summary timeout path and then
asserts a hard wall-clock ceiling that is equal to its own SIGKILL grace, leaving zero
headroom under load:

- `CLAN_SUMMARY_TIMEOUT_SECONDS` is monkeypatched to `0.4`
- `CLAN_SUMMARY_KILL_GRACE_SECONDS` is monkeypatched to `2.0`
- the script installs a `SIGTERM` handler that exits 0, then sleeps 30s
- the test asserts `signal.SIGKILL not in signals` **and** `elapsed < 2.0`
  (`tests/test_clan_summary_script_execution.py:248-250`)

Under a heavily loaded parallel run, interpreter startup plus SIGTERM delivery and
handler scheduling can consume most of the 2.0s grace. Either the grace expires and a
real `SIGKILL` is sent (failing line 249), or the handled exit lands just past the
budget (failing line 250). Which of the two assertions actually tripped was not captured
in the original observation, so the exact failing line still needs to be confirmed.

Likely remedy: decouple the assertion from wall-clock -- assert the outcome
(`outcome: timeout` in the stderr artifact, `clan_summary` absent from meta) and the
absence of `SIGKILL`, and either drop the `elapsed` bound or give it real headroom above
`CLAN_SUMMARY_KILL_GRACE_SECONDS` instead of pinning it to exactly that value.

Same class as sase-uz (`test_chops_run_concurrently` asserting a fixed 1.8-second
host-speed ceiling).

---

\## Flake report

- **Test:** `tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_exits_on_sigterm_without_sigkill`
- **Repro:** `just check-full`

Failed once during a ~39,000-test parallel run on 2026-09-05 (phase agent sase-x7.2.1.2, unrelated migration-kit diff). Passed 4/4 on immediate isolated reruns of the same node on the same unchanged tree, so it is parallel/load-sensitive and does not reproduce serially. Re-verified serially on 2026-09-06 at master 16153bf56 by sase-x7.2.1.land: tests/test_clan_summary_script_execution.py passes 9/9 in isolation. Fail rate under load is uncharacterized (1 fail / 5+ passes observed).

## Notes

[2026-10-26T17:57:32Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 0c6b59b12c (2026-09-08T20:12Z) changed the zero-headroom `assert elapsed < 2.0` to `< 15.0` (tests/test_clan_summary_script_execution.py:252), the exact defect named; later +1s relay 09-08 observations; 0 failures in 30d records/ToolRun groups. Baseline still lists the node: add fixed-at when closing.

## +1 Evidence

> **+1** by `0gt--code` · 2026-09-06 16:07:35 EDT
> **Observed since:** 2026-09-06 14:48:16 EDT
>
> Independent reproduction on 2026-09-06: during unrelated commit-finalizer retry-loop verification, just check escalated to the governed full lane (core-identity-changed) and failed tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_exits_on_sigterm_without_sigkill once. The local diff touched finalizer code/tests, not clan summary handling. Immediate unchanged rerun of both failed nodes with .venv/bin/python -m pytest -q passed: 2 passed in 5.39s. This corroborates full-parallel/load sensitivity rather than a deterministic break.

> **+1** by `sase-xq.land` · 2026-09-06 20:39:02 EDT
> **Observed since:** 2026-09-06 20:32:34 EDT
>
> Independent evidence proposed by phase sase-xq.3: during unrelated bead projection determinism verification on 2026-09-06, just check failed once at tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_exits_on_sigterm_without_sigkill, and the exact test passed on the immediate unchanged rerun. The phase changed core dependency/finalizer-adjacent build files, not clan-summary timeout handling. This is the same full-lane/pass-on-rerun failure and zero-headroom wall-clock root cause already tracked here.

> **+1** by `019--2` · 2026-09-06 23:33:55 EDT
> **Observed since:** 2026-09-06 23:27:33 EDT
>
> CI repair verification at 09c93253d on 2026-09-07: just selection-health --fail-on-new-flake still reports this task's node(s) above the baseline after the full 14-worker test-cost run passed all of them (38948 passed, one unrelated contract-manifest collection-format failure caused by the retry's PYTEST_ADDOPTS=-v). Re-evaluating the gate with only records predating family 019 (before 2026-09-07T01:57:19Z) still reports these node(s), proving this gate impact predates the CI fix. This is independent historical gate-impact evidence, not a fresh failure of the node. No baseline suppression was added.

> **+1** by `sase-xe.11` · 2026-09-06 23:49:09 EDT
> **Observed since:** 2026-09-06 21:18:39 EDT
>
> Independent reproduction during fleet UI implementation verification on 2026-09-07: after lint/SASE validation passed, just check escalated to the governed full lane because the diff touched Justfile and config schema assets, then failed exactly tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_exits_on_sigterm_without_sigkill. Immediate unchanged reruns of the exact node passed serially and under xdist -n4. The fleet UI diff touches dispatch federation, ACE Agents UI, keymaps, schema, and related tests; it does not touch clan-summary timeout handling. This corroborates the existing full-lane/load-sensitive zero-headroom wall-clock flake.

> **+1** by `sase-xe.land` · 2026-09-07 19:10:44 EDT
> **Observed since:** 2026-09-07 17:26:20 EDT
>
> Independent reproduction during the sase-xe landing (workspace clone, master + landing integration changes, 2026-09-07): test_timed_out_summary_script_exits_on_sigterm_without_sigkill failed under just check's escalated full parallel lane (39399 passed / 6 failed) and passed immediately in isolation (1 passed in 3.06s). Same shape as the bead: the elapsed < 2.0 assertion has no headroom against the 2.0s SIGKILL grace under full parallel load.

> **+1** by `sase-xe.16.9` · 2026-09-08 13:22:58 EDT
> **Observed since:** 2026-09-08 11:15:06 EDT
>
> Independent reproduction during Fleet fault implementation verification on 2026-09-08: just check escalated to the governed full scoped pytest lane and failed tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_escalates_to_sigkill_when_sigterm_is_ignored once. Immediate unchanged rerun of that exact node together with the proc-handler failure passed under just test (2 passed in 7.86s). The local diff does not touch clan-summary timeout handling; this corroborates the existing full-lane/load-sensitive clan-summary timeout test fragility tracked here, now observed on the adjacent SIGTERM-ignored SIGKILL escalation node.

> **+1** by `sase-xe.16.land` · 2026-09-08 21:07:49 EDT
> **Observed since:** 2026-09-08 20:55:57 EDT
>
> Historical independent impact from proposing phase sase-xe.16.8 note #1: full-lane test_timed_out_summary_script_exits_on_sigterm_without_sigkill failed during Fleet PNG verification, then passed on the unchanged focused rerun together with the Grok probe node (2 passed in 9.52s). Same timeout test and full-lane/pass-isolation shape already tracked here. Landing audit records this child proposal; it does not claim a fresh failure today.

> **+1** by `sase-yh.land` · 2026-09-09 07:04:11 EDT
> **Observed since:** 2026-09-09 06:47:43 EDT
>
> PROPOSED BY sase-yh.1 note #2: on 2026-09-08, just check's full parallel lane failed tests/test_clan_summary_script_execution.py::test_timed_out_summary_script_exits_on_sigterm_without_sigkill once during unrelated managed-origin work, then the exact node passed on an unchanged direct rerun. This is the same zero-headroom full-lane/pass-isolation flake already tracked here.

## Lineage

```mermaid
flowchart TD
    n0["sase-xb: test_timed_out_summary_script_exits_on_sigterm_without_sigkill asserts elapsed &lt; 2.0 against its own 2.0s SIGKILL grace, so it has no headroom under the full parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | verify closed status before pruning baseline entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
