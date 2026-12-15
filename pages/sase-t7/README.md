# Bead: sase-t7 — test\_facade\_try\_disable\_one\_winner\_under\_process\_contention flakes under the full parallel lane: a 2s start-file poll and 10s communicate timeout across 6 spawned interpreters

[Bead Pages](../README.md) / sase-t7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-su.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.land/README.md) · **Size:** small
**Created:** 2026-08-24 16:32:43 EDT · **Closed:** 2026-11-17 11:02:52 EST

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-25T04:35:14Z by a +1 from @sase-18f.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n4.5.4][1] | sase-n4.5.4 phase .1 owns the first-writer disable facade this test covers (the test and try_disable_provider landed together in 665a22ac5), so its worker is the natural owner of the rendezvous timeouts |
| related | [bead:sase-tu][2] | Prior single-node instance of the same short-wait-ceiling class this audit generalizes. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n4/sase-n4.5.4.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tu/README.md

<!-- sase:links:end -->

## Description

`tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention`
failed once in a full parallel `just test` run on a clean master tree
(HEAD ad9ed74af, no local diff) and passed 5/5 on immediate serial reruns of
the same tree. Discovered by the `sase-su` epic land agent while running the
combined-tree verification for epic sase-su ("Drain stranded agents when an LLM
provider is disabled"); sase-su changes no provider-disable code
(`src/sase/llm_provider/provider_disable.py` and this test were last touched by
`4d945b1cd`, long before the epic), so the epic did not cause this.

ROOT CAUSE (precise, hence the `small` size): the test spawns six real Python
subprocesses and gates them on two hardcoded, unforgiving wall-clock timeouts
that cannot hold under the parallel lane's own contention:

- each worker polls for the `start` rendezvous file for at most `400 * 0.005s`
  = **2 seconds** before `raise SystemExit('start file never appeared')`
  (tests/test_provider_disable.py:146-151), and
- the parent then calls `process.communicate(timeout=10)` and asserts
  `process.returncode == 0` (tests/test_provider_disable.py:181-182).

Six fresh interpreter startups plus a `sase.llm_provider.provider_disable`
import each, racing four xdist workers and other agents' concurrent
`just check` runs on the same host, routinely exceed a 2s cold-start budget.
Nothing about first-writer correctness is being measured by those constants —
they are only a rendezvous. The fix is to derive both budgets from load (or
raise them substantially) and to replace the file-poll rendezvous with one that
cannot expire, so the test still proves "exactly one winner" without asserting
a machine-speed floor.

This is the same "fails under the full parallel lane, passes serially" class as
sase-pg, sase-qp, sase-qm, sase-qo, sase-qr, sase-sf, sase-si, sase-t3 and
sase-t6, but on a distinct node with its own concrete cause.

---

\## Flake report

- **Test:** `tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention`
- **Repro:** `just test`

Fail rate 1/1 under the full parallel lane, 0/5 serially on the same tree.

- PARALLEL (failed): `just test` at HEAD ad9ed74af, clean tree, `pytest -n 4 --dist=worksteal -m 'not slow and not visual'`, on a host simultaneously running two other agents' `just check` invocations. Result: `2 failed, 36822 passed, 13 skipped in 1464.55s`; this node was one of the two (the other, tests/test_config_schema.py::test_default_config_matches_public_schema, is an unrelated confirmed schema drift already recorded on active epic sase-sp).
- SERIAL (passed 5/5): `for i in 1 2 3 4 5; do .venv/bin/python -m pytest -q -p no:randomly 'tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention'; done` on the identical tree -> pass=5 fail=0. A single isolated rerun also passed in 4.56s (0.53s call).

Does not reproduce serially. Reproduces only under concurrent load, consistent with the 2s start-file poll and 10s communicate timeout described above.

## Notes

[2026-11-17T16:02:52Z · 1dg] Backlog triage: fixed by 229f85a998 (2026-11-08) "fix(test): keep contended subprocess waits load-tolerant" — the 2s start-file poll and 10s communicate timeout are now LOAD_TOLERANT_TIMEOUT deadlines (tests/test_provider_disable.py). No failure since.

## +1 Evidence

> **+1** by `sase-um.5.1.land` · 2026-08-28 03:27:23 EDT
> **Observed since:** 2026-08-28 03:18:18 EDT
>
> PROPOSED BY sase-um.5.1.3 note #8. tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention failed once during a full-suite escalation after the core-pin ratchet, then passed in a direct same-tree rerun in 3.18s. This matches sase-t7s process-contention rendezvous timeout defect and is unrelated to the release-gate epic.

> **+1** by `sase-18f.land` · 2026-09-25 00:35:14 EDT
> **Observed since:** 2026-09-24 22:45:42 EDT
>
> Proposed by sase-18f.3 (PROPOSED FOLLOW-UP #3, 2026-09-24): tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention hit a subprocess timeout in the full just test lane on clean master d5aa86dfc-era tree, then passed 3/3 in isolation (10.3s/3.7s/3.5s). Same cold-start rendezvous timeout shape this bead describes; routed here by the sase-18f land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-t7: test_facade_try_disable_one_winner_under_process_contention flakes under the full parallel lane: a 2s start-file poll and 10s communicate timeout across 6 spawned interpreters [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18f.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md

<!-- sase:referenced-by:end -->
