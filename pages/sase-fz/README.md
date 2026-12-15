# Bead: sase-fz — Import Pillow lazily in tests/ace/tui/visual/conftest.py

[Bead Pages](../README.md) / sase-fz

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fp.8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fp.8.3/README.md) · **Size:** xsmall
**Created:** 2026-08-06 02:34:02 EDT · **Closed:** 2026-08-06 15:14:06 EDT

## Description

tests/ace/tui/visual/conftest.py imports Pillow at module import time, which forces just test and just test-cov to run the _setup-visual Justfile recipe even though those two lanes never execute the PNG visual snapshot suite. just test-scoped already avoids this cost. Making the Pillow import lazy (deferred into the fixtures/tests that actually need it) would let just test and just test-cov drop _setup-visual the same way. Carried from Tier 0 of the epic plan; proposed by epic sase-fp's land phase (sase-fp.8.3).

## Notes

[2026-08-06T19:14:06Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. The owner asked for the seven highest-impact open tasks and for everything else to be closed with a reason; these nine are the epic sase-fp aftermath that improves an already-working lane rather than fixing broken behavior. Specifically: sase-ft (share the import-graph cache host-locally, ~8.4s once per fresh workspace), sase-fu (re-measure the depth-3 selection table — advisory only, the default is still depth 2), sase-fv (correlate CI failures with local selection manifests), sase-fw (attribute the escalation-rate delta to coverage contexts), sase-fx (coverage-contexts baseline beyond 14-day retention — degradation is graceful, it falls back to the static closure), sase-fz (lazy Pillow import to drop _setup-visual from two lanes), sase-g0 (32s whole-repo collect-only in the contract-manifest test, which now costs the full lane rather than the default scoped one), sase-g1 (a single 'gw22' xdist worker-crash node ID polluting the selection-health store — deletable by hand today), and sase-fg (88s of archive-scale dismissed-bundle setup, which the scoped lane only pays when selected). The one member of this class kept open is sase-g9, because a thin coverage baseline winning on mtime degrades selection ground truth and can therefore make a scoped check pass when it should fail — a correctness problem, not a cost one. Refile any of these individually with fresh measurements if the two-speed lane's cost or accuracy becomes an actual blocker.

## Lineage

```mermaid
flowchart TD
    n0["sase-fz: Import Pillow lazily in tests/ace/tui/visual/conftest.py [closed]"]
```
