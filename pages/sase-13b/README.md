# Bead: sase-13b — Selection-health flake: sidecar clone retries transient transport failures

[Bead Pages](../README.md) / sase-13b

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:46:24 EDT · **Closed:** 2026-10-27 09:01:50 EDT

## Description

\## Flake report

- **Test:** `tests/sdd_store/test_sidecar_clone_retry.py::test_sidecar_clone_retries_transient_transport_failures
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260918T195358Z-0320daed701f-3552402-full-run.json, last
20260919T031955Z-5d158ad65ba9-1026505-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-10-27T13:01:50Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_sidecar_clone_retries_transient_transport_failures has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:49:26 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

## Lineage

```mermaid
flowchart TD
    n0["sase-13b: Selection-health flake: sidecar clone retries transient transport failures [closed]"]
```
