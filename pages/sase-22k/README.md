# Bead: sase-22k — sase-bob: redo route test reads missing Directory.stores field

[Bead Pages](../README.md) / sase-22k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-22a--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22a.md) · **Size:** small
**Created:** 2026-12-21 17:38:32 EST

## Description

The full Bob check and an isolated rerun fail this pytest node with AttributeError: Directory has no attribute stores. The test setup writes h.directory.stores before asserting that redo rechecks the route. The current Directory fixture exposes projects_list instead. Observed at Bob checkout HEAD 10f461a611d6bd085e4b43fbf8231b12854d917b; the recovery changes do not touch the redo test or Directory fixture.

---

\## CI failure

- **Node:** `tests/test_reactions.py::test_redo_rechecks_route_before_retrying_failed_draft`

The same AttributeError occurred in the full Bob check and in an isolated rerun on the unchanged working tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-22k: sase-bob: redo route test reads missing Directory.stores field [open]"]
```
