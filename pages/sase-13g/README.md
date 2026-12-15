# Bead: sase-13g — Selection-health flake: proc dispatch rebinds launch hold and settlement releases it

[Bead Pages](../README.md) / sase-13g

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:48:32 EDT · **Closed:** 2026-10-27 09:02:11 EDT

## Description

\## Flake report

- **Test:** `tests/test_launch_proc_runtime.py::test_proc_dispatch_rebinds_launch_hold_and_settlement_releases_it
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 3 full-run failure records across 3 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260918T232343Z-01f5cb9e3e0f-12715-full-run.json, last
20260919T053329Z-17084a6e275a-3320446-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-10-27T13:02:11Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_proc_dispatch_rebinds_launch_hold_and_settlement_releases_it has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:51:34 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

> **+1** by `sase-11y.11.land` · 2026-09-21 11:41:49 EDT
> **Observed since:** 2026-09-21 09:56:29 EDT
>
> Failed in the sase-11y.11 land agent's parallel just test-scoped lane (workspace sase_32, master f330e2b94 plus landing edits to procs/service/file-hook/bead-sync code; 16819 passed/9 failed, 4 workers, 40 min under host load). Passed when rerun alone on the same tree (-p no:randomly). Serial fail rate 0/1, parallel 1/1.

> **+1** by `sase-16k.land` · 2026-09-22 18:22:22 EDT
> **Observed since:** 2026-09-22 18:11:48 EDT
>
> Proposed by sase-16k.2 (PROPOSED FOLLOW-UP note #4, 2026-09-22): proc dispatch rebind test failed in that phase's just check scoped lane on master near 9aa46d006 and passed in isolation; the keymap-only diff did not touch proc launch code.

## Lineage

```mermaid
flowchart TD
    n0["sase-13g: Selection-health flake: proc dispatch rebinds launch hold and settlement releases it [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16k.land][1] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md

<!-- sase:referenced-by:end -->
