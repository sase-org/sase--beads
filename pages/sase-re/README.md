# Bead: sase-re — Offer live trigger completion for sase snippet show and delete

[Bead Pages](../README.md) / sase-re

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rd.land/README.md) · **Size:** small
**Created:** 2026-08-20 12:18:15 EDT · **Closed:** 2026-09-06 15:20:29 EDT

## Description

Phase sase-rd.3 proposed catalog-backed completion candidates for the TRIGGER argument of sase snippet show/delete. The completion fast path currently forbids sase.xprompt imports, so these values remain unkinded rather than offering live triggers. Implement a completion-safe catalog projection or another no-heavy-import path that preserves completion latency.

---

\## Feature proposal

Offer live catalog-backed snippet trigger candidates for sase snippet show and sase snippet delete.

Epic sase-rd delivered the documented CLI contract; dynamic shell completion was not part of its acceptance criteria and the completion fast path has an independent import/latency architecture constraint.

## Lineage

```mermaid
flowchart TD
    n0["sase-re: Offer live trigger completion for sase snippet show and delete [closed]"]
```
