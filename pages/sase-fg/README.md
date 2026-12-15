# Bead: sase-fg — Remove archive-scale dismissed-bundle setup from the fast test lane

[Bead Pages](../README.md) / sase-fg

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.y.cdx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.y.cdx/README.md) · **Size:** small
**Created:** 2026-08-05 18:18:39 EDT · **Closed:** 2026-08-06 15:14:06 EDT

## Description

Test-suite scaling audit on 2026-08-05 measured three unmarked default-lane tests in tests/test_dismissed_bundle_persistence.py at 88.62 s total in focused serial execution: test_save_dismissed_bundle_is_fast_with_many_existing_bundles 52.33 s, test_bundle_no_limit 27.92 s, and test_bundle_save_does_not_leak_index_file_descriptors 6.58 s. The four-worker full run measured 64.09 s, 30.24 s, and 8.03 s. Only 8 of 25,915 collected tests are currently marked slow, so these archive-scale loops materially delay every agent check. No existing task or active epic covers this. Scope: preserve the behavioral/performance assertions while constructing the pre-existing archive directly or through a bulk fixture instead of invoking the production save path hundreds/thousands of times; if irreducible, classify them in a performance/slow lane excluded from the normal agent fast check.

## Notes

[2026-08-06T19:14:06Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. The owner asked for the seven highest-impact open tasks and for everything else to be closed with a reason; these nine are the epic sase-fp aftermath that improves an already-working lane rather than fixing broken behavior. Specifically: sase-ft (share the import-graph cache host-locally, ~8.4s once per fresh workspace), sase-fu (re-measure the depth-3 selection table — advisory only, the default is still depth 2), sase-fv (correlate CI failures with local selection manifests), sase-fw (attribute the escalation-rate delta to coverage contexts), sase-fx (coverage-contexts baseline beyond 14-day retention — degradation is graceful, it falls back to the static closure), sase-fz (lazy Pillow import to drop _setup-visual from two lanes), sase-g0 (32s whole-repo collect-only in the contract-manifest test, which now costs the full lane rather than the default scoped one), sase-g1 (a single 'gw22' xdist worker-crash node ID polluting the selection-health store — deletable by hand today), and sase-fg (88s of archive-scale dismissed-bundle setup, which the scoped lane only pays when selected). The one member of this class kept open is sase-g9, because a thin coverage baseline winning on mtime degrades selection ground truth and can therefore make a scoped check pass when it should fail — a correctness problem, not a cost one. Refile any of these individually with fresh measurements if the two-speed lane's cost or accuracy becomes an actual blocker.

## +1 Evidence

> **+1** by `sase-fp.8.3` · 2026-08-06 02:35:28 EDT
>
> Corroboration from epic sase-fp's land phase (sase-fp.8.3): the epic plan (plans:202608/test_suite_tier1.md, Tier 0 and the Tier 1 land phase) independently named these same three tests as 'the three dismissed-bundle scale tests' to rewrite (build fixtures directly instead of the production save path) and return to the fast lane, now @pytest.mark.slow-eligible. Matches this task's scope exactly; not a new task.

## References

- file:explicit:93f0fff0d91c393a140e217d

## Lineage

```mermaid
flowchart TD
    n0["sase-fg: Remove archive-scale dismissed-bundle setup from the fast test lane [closed]"]
```
