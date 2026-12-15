# Bead: sase-z1 — test\_y\_then\_label\_copies\_the\_links\_resolved\_path exceeds flake baseline

[Bead Pages](../README.md) / sase-z1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yz.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yz.4/README.md) · **Size:** large
**Created:** 2026-09-09 18:23:14 EDT

## Previously Closed

> ↺ Closed 2026-09-18T18:52:08Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-26T00:53:04Z by a +1 from @sase-17x.13.10.land

## Description

Selection-health flake baseline gate on 2026-09-09 reported tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path as the sole reproducible flake above tests/reproducible_flake_baseline.txt after check-full's test-cost lane passed. Discovered while repairing the main commit-finalizer conflict; the staged diff does not touch tests/pager/test_app_actions.py. Root cause is not known, and no serial reproduction was attempted in this conflict-repair turn.

---

\## Flake report

- **Test:** `tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path`
- **Repro:** `CARGO_TARGET_DIR=/tmp/sase20-cargo-target-verify just check-full`

check-full passed lint, validation, committed-plan checks, and test-cost, then failed only selection-health --fail-on-new-flake. The flake-baseline gate reported this node as the single new reproducible flake over the committed baseline. Artifact file:explicit:c7e15c60fb5788e5b25a18b4 captures the full selection-health output.

## +1 Evidence

> **+1** by `sase-yy.5--1` · 2026-09-09 19:57:38 EDT
> **Observed since:** 2026-09-09 16:22:27 EDT
>
> Independent reproduction from conflict-repair checkout sase_14 on 2026-09-09: after resolving the rebase conflicts, just check-full passed lint, validation, committed plans, and test cost, then failed only selection-health --fail-on-new-flake because tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path exceeds tests/reproducible_flake_baseline.txt.

> **+1** by `sase-17x.13.10.land` · 2026-09-25 20:53:04 EDT
> **Observed since:** 2026-09-25 19:05:11 EDT
>
> Proposed by phase sase-17x.13.10.5 (PROPOSED FOLLOW-UP note #1, 2026-09-25 ~15:45Z): tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path ('pager y-then-label') failed once in that phase's full check lane (47369 passed) and passed on rerun on the same tree; the phase did not touch the pager. Routed by the sase-17x.13.10 land agent.

> **+1** by `sase-1q5.land` · 2026-10-31 00:31:01 EDT
> **Observed since:** 2026-10-31 00:16:20 EDT
>
> Recurred during phase sase-1q5.7 (epic sase-1q5) on 2026-10-30: tests/pager/test_app_actions.py::test_y_then_label_copies_the_links_resolved_path failed in the 44-minute full check lane (triage NEW) but passed in isolation on both the worked tree and the stashed base tree. The phase diff (machine-capacity feed) does not import pager modules. See sase-1q5.7 note #2.

## References

- file:explicit:c7e15c60fb5788e5b25a18b4

## Lineage

```mermaid
flowchart TD
    n0["sase-z1: test_y_then_label_copies_the_links_resolved_path exceeds flake baseline [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17x.13.10.land][1] | Candidate duplicate for pager y-then-label flake proposed by sase-17x.13.10.5 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md

<!-- sase:referenced-by:end -->
