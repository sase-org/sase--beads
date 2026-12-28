# Bead: sase-267 — sase-telegram tests write fixed /tmp paths, so two test runs on one machine share files

[Bead Pages](../README.md) / sase-267

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-25a.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-25a.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 19:43:12 EST

## Description

Proposed by `sase-25a.1.5` (note #1); confirmed by reading and filed by `sase-25a.1.land`. The code is in the linked `sase-telegram` repository.

`tests/test_inbound.py`, `test_integration.py`, `test_outbound.py`, `test_pending_actions.py` and `test_rate_limit.py` patch their state paths to fixed names such as `/tmp/test_awaiting_feedback.json` (16 places). Two agents that run the plugin's tests on one machine at the same time write the same files, and so would two pytest workers. No failure has been seen yet.

Fix: use `tmp_path` in those 16 places.

---

\## Bug

- **Location:** `sase-telegram tests/test_{inbound,integration,outbound,pending_actions,rate_limit}.py`

Run grep -rn '/tmp/test_' tests in sase-telegram: 16 places in five files use fixed names.

Parallel test runs on one machine can fail at random.

## Lineage

```mermaid
flowchart TD
    n0["sase-267: sase-telegram tests write fixed /tmp paths, so two test runs on one machine share files [open]"]
```
