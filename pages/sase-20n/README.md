# Bead: sase-20n — Split the legend review and publication replay test modules that fail Master Gate lint

[Bead Pages](../README.md) / sase-20n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.land/README.md) · **Size:** small
**Created:** 2026-12-19 00:16:12 EST

## Description

On cf62396637, just toobig reproduces https://github.com/sase-org/sase/actions/runs/50441916346/job/155640143882. Split tests/ace/tui/test_legend_tui_review_and_panes.py (1100 lines from 9e752ed1b6) and tests/agents_sync/test_publication_replay_recovery.py (1430 from c48595640e) by subject into smaller modules with private shared helpers. Preserve collection, coverage, fixture behavior and existing node IDs where practical. Verify both suites, just toobig and sase tool run check. Coordinate with the release recovery plan under sase-1zz.6 to avoid concurrent edits. The queue issue is tracked separately in sase-20m.

---

\## CI failure

- **Node:** `just _lint-toobig`

Both CI and local toobig counted 1100 and 1430 lines against a static 1000-line limit.

## References

- file:explicit:73cf1614a5fa1760f3e1fc5f

## Lineage

```mermaid
flowchart TD
    n0["sase-20n: Split the legend review and publication replay test modules that fail Master Gate lint [open]"]
```
