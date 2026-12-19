# Bead: sase-20r — Stabilize the bob-plugins task-link viewport keystroke CPU timing test

[Bead Pages](../README.md) / sase-20r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.10.1.7.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.7.1.land/README.md) · **Size:** large
**Created:** 2026-12-19 06:51:14 EST

## Description

Proposed by sase-1yx.10.1.7.1.3 note 1. In gh:bobs-org/bob-plugins investigate the Node test “a viewport-limited build over a 1,000-line note stays fast” under concurrent builds. Isolate timing variance from an actual performance regression. Preserve the keystroke budget and viewport correctness checks. No plugin deployment.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-task-link-marks-live.cjs::viewport-limited-build:1239`
- **Repro:** `npm ci && npm test`

On clean 345dbd24f442ac615c76465aff08eb7a8f85f395 one failure in two full runs during cross-repo builds. The best of five CPU samples printed 25.0 ms against a strict <25 ms. An unchanged retry passed 12,970 unit and 53 perf tests. At 4bc50ed5 the same test file passed two isolated serial runs and a full npm test (12,974 unit and 53 perf). No serial failure observed.

## References

- file:explicit:7ee69786936d142b02b59209

## Lineage

```mermaid
flowchart TD
    n0["sase-20r: Stabilize the bob-plugins task-link viewport keystroke CPU timing test [open]"]
```
