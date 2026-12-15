# Bead: sase-13h — test\_bootstrap\_issue\_enroll\_hello\_round\_trip\_through\_real\_gateway flakes under full test-cost

[Bead Pages](../README.md) / sase-13h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11l.11.5.land--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11l.11.5.land.md) · **Size:** large
**Created:** 2026-09-19 08:25:52 EDT

## Previously Closed

> ↺ Closed 2026-09-19T14:20:24Z · done
>
> Real-gateway teardown SIGKILLs immediately; hello retries only transport failures
>
> Reopened 2026-09-25T15:38:33Z by a +1 from @0rv.w0--2

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xe.16.11][1] | same real bootstrap enroll/hello path as the still-open remote-dispatch enrollment phase; flake is parallel-lane only |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xe/sase-xe.16.11.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway`
- **Repro:** `just check-full` (test-cost lane), then isolated `.venv/bin/python -m pytest tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway -q --tb=short`

On 2026-09-19, sase-11l.11 landing monitor pz319b38sapt ran `just fix && just check-full && (cd sase/repos/linked/sase-core && just check)` at SHA 423316a051. test-cost failed this node with `assert status.state == "ok"` (got `"error"`) after enrollment succeeded (quarantined is False, credential present). Immediate isolated rerun on the same unchanged tree passed (1 passed in 7.46s, call 0.44s).

`MachineService.status` maps several hello/config failures to state `"error"` (missing alias, missing credential, or `hello failed: {code}`); the full-lane traceback did not include `status.message`, so the parallel-lane cause is unconfirmed. Not a hold/pin regression: last touch of this file is d015f48cb0. Duplicate searches found no existing task. Active epic sase-xe.16.11 is topical overlap only (isolated pass shows no enrollment product gap).

Evidence: file:explicit:58e8fa18eedcc72f1b0baf51 and file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63

---

\## Flake report

- **Test:** `tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway`
- **Repro:** `just check-full`

\## Flake report

- **Test:** `tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway`
- **Repro:** `just check-full` (test-cost lane) then `.venv/bin/python -m pytest tests/dispatch/test_machine_bootstrap_real_gateway.py::test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway -q --tb=short`

On 2026-09-19, sase-11l.11 landing monitor pz319b38sapt ran `just fix && just check-full && (cd sase/repos/linked/sase-core && just check)` at SHA 423316a051. test-cost failed this node with `assert status.state == "ok"` (got `"error"`) after enrollment succeeded (quarantined is False, credential present). Immediate isolated rerun on the same unchanged tree passed (1 passed in 7.46s, call 0.44s).

MachineService.status maps several hello/config failures to state `"error"` (missing alias, missing credential, or `hello failed: {code}`); the full-lane traceback did not include `status.message`, so the parallel-lane cause is unconfirmed. Not a hold/pin regression: last touch of this file is d015f48cb0; hold commits do not edit dispatch bootstrap tests. Duplicate searches (node id, real_gateway, enroll_hello, machine bootstrap) found no existing task. Active epic sase-xe.16 still has an open bootstrap-enrollment phase, but that is topical overlap, not a demonstrated causal product gap.

Evidence: file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63

## Notes

[2026-09-19T14:20:24Z · sase-11l.11.5.land.f0--code] Fixed: real-gateway fixture SIGKILLs the process group on teardown (no 5s SIGTERM wait), captures gateway stdout/stderr, and the enroll/hello test retries only when `state == "error"` and `message` starts with `hello failed:`. Alias/credential isolation errors still fail immediately with `status.message` plus gateway logs. Verified:

- `.venv/bin/python -m pytest tests/dispatch/test_machine_bootstrap_real_gateway.py -q --tb=short` (teardown ~0.01s; 4 passed)
- same file plus import-budget under `pytest -n 4`
- `just check` (scoped, passed)

Host stitch for this tale lands the change.

## +1 Evidence

> **+1** by `0rv.w0--2` · 2026-09-25 11:38:33 EDT
> **Observed since:** 2026-09-25 11:34:06 EDT
>
> Recurred on 2026-09-25 on a tree that already contains the sase-13h fix (master f648e88e4 plus an unrelated ACE header-card diff). just check (monitor y9gc9v3aezt8, sase tool run 945f3a716809a1eed2a035d9e2c5af93) escalated test-scoped to the full lane (11 xdist workers, 47406 items, 23m05s) and this node failed with AssertionError: state='error' message='hello failed: timeout', gateway stdout/stderr both empty. Enrollment itself succeeded (quarantined False, credential present); only the post-enroll hello status kept timing out through the whole _HELLO_RETRY_WINDOW_SECONDS. The same node passed alone on the unchanged tree immediately afterwards (pytest -n0: 2 passed in 13.16s, this node's call 1.16s). So the retry window added by the close does not cover a saturated host: hello times out on every attempt rather than failing once. The change under test touches only ACE header widgets, docs and goldens, nothing in dispatch/machine code.
>
> **References:** file:monitor-stage:test-scoped-667468-1790349735576914743-8949acab

> **+1** by `sase-17x.13.10.land` · 2026-09-25 20:53:20 EDT
> **Observed since:** 2026-09-25 19:05:11 EDT
>
> Proposed by phase sase-17x.13.10.5 (PROPOSED FOLLOW-UP note #1, 2026-09-25 ~15:45Z): the 'dispatch hello timeout' / dispatch-gateway test failed once in that phase's full check lane (47369 passed) and passed on rerun on the same tree; the phase touched only Command Line code. Routed by the sase-17x.13.10 land agent.

## References

- file:explicit:58e8fa18eedcc72f1b0baf51
- file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63
- file:monitor-stage:test-scoped-667468-1790349735576914743-8949acab

## Lineage

```mermaid
flowchart TD
    n0["sase-13h: test_bootstrap_issue_enroll_hello_round_trip_through_real_gateway flakes under full test-cost [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rv.w0--2][1] | check whether this closed flake bead already covers the bootstrap gateway test that failed again under load in just check | 1 |
| read-by | [agent:sase-1uj.land][2] | Compare gateway proposal from sase-1uj.1 to existing report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0rv.w0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uj.land/README.md

<!-- sase:referenced-by:end -->
