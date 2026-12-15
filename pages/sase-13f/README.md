# Bead: sase-13f — Selection-health flake: fleet contract bindings through strict loader

[Bead Pages](../README.md) / sase-13f

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:48:07 EDT · **Closed:** 2026-10-27 09:02:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-138][1] | Both fleet-projection nodes failed in the same two eligible full-run records (20260919T002351Z and 20260919T014635Z). |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-138/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_fleet_contract_sase_core_rs.py::test_fleet_contract_bindings_are_reachable_through_strict_loader
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260919T002351Z-67614ee2b01e-1307288-full-run.json, last
20260919T014635Z-3538713c0d28-3142122-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-10-27T13:02:06Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_fleet_contract_bindings_are_reachable_through_strict_loader has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The only 1 store hit(s) are inside mass-failure records with 27+ failures each (last 2026-09-27T14:54Z). The flake-baseline gate does not count records with more than 5 failures, so these are not flake evidence. The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:51:08 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

## Lineage

```mermaid
flowchart TD
    n0["sase-13f: Selection-health flake: fleet contract bindings through strict loader [closed]"]
```
