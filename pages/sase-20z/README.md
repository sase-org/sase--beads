# Bead: sase-20z — Add publish\_bead\_mutation helper in sase.bead.sync for non-claim machine writes

[Bead Pages](../README.md) / sase-20z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:01:10 EST

## Description

Proposed by phase sase-1yx.4.1.8 (forwarded on sase-1yx.4 note #28). Verified still present in sase-bob/src/bob_sase/sase_api.py:744 (`publish_bead_claim(beads_dir, bead_id, DRAFT_AUTHOR)`).

---

\## Feature proposal

Expose a public non-raising `publish_bead_mutation(beads_dir, description)` helper in `sase.bead.sync` (backed by `sase.bead._sync_publication`) so plugins such as `sase-bob` can publish drafted beads and other machine bead mutations without borrowing `publish_bead_claim` and logging misleading 'Failed to publish bead claim transition' warnings.

Epic 2 (`sase-1yx.4.1`) was fenced off from `sase` source changes, and Epics 3–5 did not require refactoring draft publication.

## Lineage

```mermaid
flowchart TD
    n0["sase-20z: Add publish_bead_mutation helper in sase.bead.sync for non-claim machine writes [open]"]
```
