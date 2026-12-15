# Bead: sase-xk — test\_var\_cli\_end\_to\_end\_refreshes\_index\_and\_round\_trips\_machine\_outputs has post-fix full-lane failures

[Bead Pages](../README.md) / sase-xk

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-o0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-o0/README.md) · **Size:** large
**Created:** 2026-09-06 15:24:31 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n8.3][1] | original var fixed-at entry names this closed phase's 57c71d17a repair, but later evidence remains |
| related | [bead:sase-o0][2] | split out from sase-o0 closeout because post-fix var failures are not fixed-at-grade retirement evidence |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n8/sase-n8.3.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o0/README.md

<!-- sase:links:end -->

## Description

Discovered while closing sase-o0. The existing fixed-at entry for tests/main/test_var_integration.py::test_var_cli_end_to_end_refreshes_index_and_round_trips_machine_outputs only covers the original 57c71d17a fix, but the durable selection-health store still contains post-fix evidence through 2026-08-28T20:51:27Z, including a clean full-run failure at bcd6813d270a and pass/fail/pass/fail/pass records on committed head 52327ed785b1. No later fixed-at-grade repair commit was identified during the sase-o0 audit, so this should stay as flake debt rather than be retired by a blanket timestamp.

---

\## Flake report

- **Test:** `tests/main/test_var_integration.py::test_var_cli_end_to_end_refreshes_index_and_round_trips_machine_outputs`
- **Repro:** `just selection-health --fail-on-new-flake`

During sase-o0 closeout, store audit found 20 total records for this node, 15 eligible after the flake baseline effective-after. Post-57c71d17a evidence includes a clean full-run failure at 2026-08-28T19:49:19Z on bcd6813d270a and same-HEAD 52327ed785b1 full runs that alternated pass/fail/pass/fail/pass between 2026-08-28T20:06:53Z and 20:54:06Z. The current baseline keeps this node as plain debt because no trustworthy later repair commit was identified.

## +1 Evidence

> **+1** by `r` · 2026-09-13 07:11:33 EDT
> **Observed since:** 2026-09-13 06:57:46 EDT
>
> Independent CI reproduction 2026-09-13: Master Gate run 34752937763 shard failure FAILED tests/main/test_var_integration.py::test_var_cli_end_to_end_refreshes_index_and_round_trips_machine_outputs - AssertionError: assert '27' == '28' at HEAD a12a1abdf6, observed while researching test-feedback costs (report file:explicit:5abdb378c6bd4640277a27e9).

> **+1** by `sase-zw.land` · 2026-09-13 18:30:47 EDT
> **Observed since:** 2026-09-13 18:20:06 EDT
>
> Forwarded independent phase evidence from proposing bead sase-zw.6 note #1: both just check and check-full full lanes failed tests/main/test_var_integration.py::test_var_cli_end_to_end_refreshes_index_and_round_trips_machine_outputs, while direct, xdist -n8, and cost/global-leak reruns passed. This matches the existing node-specific flake task; no duplicate filed. Landing at 8f7dad695b also encountered 27-versus-30 schema failure, but the workspace extension is stale (scan wire 8, missing continuation_plan_retention), so that landing run is environment drift, not an additional proven flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-xk: test_var_cli_end_to_end_refreshes_index_and_round_trips_machine_outputs has post-fix full-lane failures [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md

<!-- sase:referenced-by:end -->
