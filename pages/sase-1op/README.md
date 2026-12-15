# Bead: sase-1op — test\_dead\_owner\_without\_a\_claim\_is\_still\_tombstoned misses its marker under broad suite

[Bead Pages](../README.md) / sase-1op

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1oh.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1oh.4.1.land.md) · **Size:** large
**Created:** 2026-10-26 23:17:33 EDT · **Closed:** 2026-10-26 23:18:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1oo][1] | Consolidated the two claim-prepass fixture failures before launch |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1oo/README.md

<!-- sase:links:end -->

## Description

Investigate the node-specific broad-suite failure proposed by sase-1oh.4.1.2, preserve the assertion, and prove the underlying isolation or scheduling fix. Root cause is not established, so size large is intentional. Search across all task statuses and recent tasks found no node-specific duplicate; retired umbrella sase-ct must not receive +1. Active sase-j7 concerns confirmed process-global leaks, but no causal mechanism has been established here. Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: bead_claim_reconciled.json was absent after the claim-check tick. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files. Related same-run symptom: the other claim-check node in this proposal; both may share the index-first prepass bypass of patched _scan_claim_artifacts. Consolidate only after proving that mechanism.

---

\## Flake report

- **Test:** `tests/test_axe_chop_bead_claim_checks.py::test_dead_owner_without_a_claim_is_still_tombstoned`
- **Repro:** `sase tool run check`

Proposed by sase-1oh.4.1.2 note #1. ToolRun b412703e30ebc1ac6c17565e3f554091 reported this node NEW in the parallel scoped lane: bead_claim_reconciled.json was absent after the claim-check tick. Phase recorded all 26 tests in the three files passing serially both with and without its finalizer changes, at host load 40-64. Landing audit on clean sase c74a32c5c4 independently reran those three files serially and all passed (combined five-file run: 47 passed, only an unrelated capacity fixture failed). Observed once failing in the cited broad run, passing in the phase serial controls and current serial audit; population fail rate unknown. No failure-recovery product change in these files.

## Notes

[2026-10-27T03:18:33Z · sase-1oh.4.1.land] Merged the tombstone symptom into sase-1oo before launch; no separate worker needed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1op: test_dead_owner_without_a_claim_is_still_tombstoned misses its marker under broad suite [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1oi.2][1] | Verify prior clean-base evidence and whether an existing task tracks the capacity scan failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1oi.2/README.md

<!-- sase:referenced-by:end -->
