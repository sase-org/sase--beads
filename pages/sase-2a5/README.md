# Bead: sase-2a5 — Half of the Master Gate runs are cancelled because one test shard passes the 20-minute limit

[Bead Pages](../README.md) / sase-2a5

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.land/README.md) · **Size:** medium
**Created:** 2026-12-31 11:31:03 EST

## Description

Half of the recent Master Gate runs end as cancelled, because one test shard reaches
`timeout-minutes: 20` in `.github/workflows/master-gate.yml`. Of the last 40 runs on
2026-12-31, 20 were cancelled, 13 failed and 7 passed. In all 14 cancelled runs that I
opened, exactly the cancelled shards had run for 1208 to 1217 seconds. It is a different
shard each time (1, 2, 3, 5, 6 and 8). In run 52996480033, shard 1 was at 86% and still
printing passes when it was stopped, so it was slow and did not hang.

Shard times in seconds of run 52983431790 (57add0caa5), which passed:

- test (6): 880
- test (7): 733
- test (4): 647
- test (3): 955
- test (2): 1056
- test (1): 944
- test (5): 858
- test (8): 915

A cancelled gate says nothing about its commit, and it hides real failures. The comment
in the workflow says that no job may have a limit over 20 minutes, so the fix is
probably more shards or a better split by duration, not a higher limit.

Found while landing sase-26h.1, whose last commit 308499974a lost shard 1 this way.

---

\## CI failure

- **Node:** `.github/workflows/master-gate.yml::test (shard)`

The limit was reached in 20 of 40 runs, always at about 1215 seconds and on changing shards, while tests still passed. The shards are too long for the limit.

## Lineage

```mermaid
flowchart TD
    n0["sase-2a5: Half of the Master Gate runs are cancelled because one test shard passes the 20-minute limit [open]"]
```
