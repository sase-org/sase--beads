# Bead: sase-13d — Selection-health flake: projection query omits waiting-only and keeps done rows

[Bead Pages](../README.md) / sase-13d

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:47:16 EDT · **Closed:** 2026-10-27 09:01:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13e][1] | Same agents-list projection module; both failed in the same two eligible full-run records (20260918T230043Z and 20260918T232523Z). |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13e/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_agent_loader_agents_list_projection.py::test_projection_query_omits_waiting_only_and_keeps_done_rows
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260918T230043Z-01f5cb9e3e0f-3655627-full-run.json, last
20260918T232523Z-5d158ad65ba9-46092-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-10-27T13:01:55Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_projection_query_omits_waiting_only_and_keeps_done_rows has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:50:16 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

## Lineage

```mermaid
flowchart TD
    n0["sase-13d: Selection-health flake: projection query omits waiting-only and keeps done rows [closed]"]
```
