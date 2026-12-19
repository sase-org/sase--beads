# Bead: sase-218 — sase-bob: surface orphan bob beads from ID-collision holds in doctor and harvest

[Bead Pages](../README.md) / sase-218

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:11:28 EST

## Description

Proposed by phase sase-1yx.4.1.8 (forwarded on sase-1yx.4 note #27). Verified in `sase-bob/src/bob_sase/health.py` and `harvest.py` that no orphan-bead check exists.

---

\## Feature proposal

Add aggregate-only (counts only, no vault text) reporting of orphan `bob` beads matching held `ID collision` requests (duplicate matching beads, non-bob bead, foreign fields, or bead owned by another request) in `sase bob doctor` / harvest so Bryan can see and close them.

Epic 2 (`sase-1yx.4.1`) prioritized fail-closed collision holding; operator orphan reporting is follow-on observability.

## Lineage

```mermaid
flowchart TD
    n0["sase-218: sase-bob: surface orphan bob beads from ID-collision holds in doctor and harvest [open]"]
```
