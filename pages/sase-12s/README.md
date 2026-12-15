# Bead: sase-12s — A completed run whose assigned bead is still open is recorded as plain success, and wait\_checks never flags bead waits on it

[Bead Pages](../README.md) / sase-12s

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5.final` · **Size:** large
**Created:** 2026-09-18 08:25:19 EDT · **Closed:** 2026-10-27 09:14:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16i][1] | Same false-success class: a run whose assigned bead is still open is recorded as plain success; the watchdog kill feeds it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16i/README.md

<!-- sase:links:end -->

## Description

Nothing checks the bead post-condition when a run ends: a phase agent that hits an external blocker (PyPI release, red host-wide gate) records a PROPOSED FOLLOW-UP, leaves its bead in_progress, and exits green. Dependents waiting on the bead stall indefinitely and no alert fires, because _identity_terminal_blocker in sase_chop_wait_checks.py requires a done marker with a non-success outcome. Overnight 2026-09-17 this idled apollo ~6h: sase-zr.7.1.1.5.4.1 note #1 (23:50 EDT) recorded the PyPI 0.34.50 floor blocker and kept the bead open; .4.2 and .4.land waited until a manual epic rerun at 05:42 closed it (the rerun closed on the same evidence - close criteria are unbounded model judgement). Same mechanism holds sase-11h.4, sase-11i.6.4, sase-11o.2 open 2-3 days. Fix direction: runner post-condition after a completed run with an assigned phase/land bead - open bead + no live family handoff + not explicitly blocked => record completed_blocked (not success) and raise one actionable EpicStalled notification. Pairs with a first-class 'sase bead block --on release|global-gate|human' state.

---

\## Bug

- **Location:** `runner outcome recording (host completion path); src/sase/scripts/sase_chop_wait_checks.py:_identity_terminal_blocker`

Have a phase agent leave its assigned bead open with a PROPOSED FOLLOW-UP and finish normally; observe dependents WAITING forever with no notification (sase-zr.7.1.1.5.4.1, 2026-09-17 23:50 EDT)

Silent overnight epic stalls requiring 3 AM human intervention; three epics stalled 2-3 days undetected

## Notes

[2026-10-27T13:14:16Z · sase-1oh.land--1] Re-triage (sase-1oh.land follow-up, 2026-10-27): already fixed by closed epic sase-1ok. This bead's harm was dependents waiting forever on a bead left open by a run that ended green, with no alert. That is now covered:
- sase-1ok.1 (98cb07ebb8, 13abbfb01e): the stranded-work collector sees single-turn sessions and classifies an unclosed phase bead with no live owner as stranded.
- sase-1ok.2 (fabfff06e0, then c74a32c5c4): wait_checks raises one deduplicated, self-dismissing notification per stranded bead that a live waiter is blocked on, with a relaunch command. A pending monitor or gate handoff suppresses it.
Verified at c687d8b6eb: tests/test_axe_chop_wait_checks_stranded_beads.py and tests/test_stranded_single_turn.py, 30 passed (for example test_single_turn_unclosed_phase_is_stranded and test_stranded_bead_waiters_share_one_notification).
Residual, not tracked separately: the run outcome is still recorded as success; the stranded classification and the wait alert are the signal instead. +1 if a stall goes unalerted again.

## References

- file:explicit:1eb45f0014c7519cc6731e74

## Lineage

```mermaid
flowchart TD
    n0["sase-12s: A completed run whose assigned bead is still open is recorded as plain success, and wait_checks never flags bead waits on it [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0q8][1] | Muse background-wait research: check status of related wait/monitor beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0q8/README.md

<!-- sase:referenced-by:end -->
