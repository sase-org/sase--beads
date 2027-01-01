# Bead: sase-2b6 — An unknown keyword beside capacity= on %queue reports that capacity was renamed

[Bead Pages](../README.md) / sase-2b6

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2a0.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 15:50:26 EST

## Description

Proposed by phase bead `sase-2a0.1.1` (notes #3 and #4); reproduced and filed by the `sase-2a0.1` land agent on master 7590e75557. It predates that epic.

Root cause: `_has_legacy_capacity_keyword_error` in `src/sase/macro/queue_directive.py` looks for the word "capacity" in any `unknown-queue-keyword` message. Every such message lists `capacity=` as a valid keyword, so `collect_queue_fields` always retries with `capacity=` renamed to `runners=`. Current cores refuse that spelling with the "has been renamed" error, which replaces the real one.

Fix direction: the retry only served wheels from before `capacity=` existed. Remove it if the supported `sase-core-rs` window no longer includes them. Otherwise retry only when the refused keyword itself is `capacity=`.

---

\## Bug

- **Location:** `src/sase/macro/queue_directive.py:_has_legacy_capacity_keyword_error`

Launch or parse "%q(capacity=3, foo=1) hi". The error says "%queue(capacity=...) has been renamed. Use %queue(capacity=N) or %q:N" and never names foo=.

A typo in any other %queue keyword, such as prio= or wieght=, is hidden behind advice that cannot fix it.

## Lineage

```mermaid
flowchart TD
    n0["sase-2b6: An unknown keyword beside capacity= on %queue reports that capacity was renamed [open]"]
```
