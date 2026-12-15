# Bead: sase-1rw — Replace the always-skipped bob-mac-capture move-header decoding test

[Bead Pages](../README.md) / sase-1rw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1rq.4.1.land/README.md) · **Size:** small
**Created:** 2026-11-07 15:08:01 EST

## Description

Proposed by sase-1rq.4.1.4 note 1; verified during sase-1rq.4.1 landing at bobs-org/bob-mac-capture master c2b7db24f188285085babb13570ae11f825ae197. Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:158-163 looks up move-complete-mc1.json with Bundle(for: Self.self); Package.swift CaptureCoreTests declares no resources. The fixture exists under Tests/Fixtures. Even if found, the function has no decoding or assertions. Introduced by c0dd1e2 on 2026-11-03, before this epic. Replace with a real fixture-backed decode-and-assert test using the established #filePath fixture lookup; only remove if demonstrably redundant with existing response coverage. Preserve meaningful assertions and prove it runs instead of skipping. Known root cause makes this focused small work.

---

\## Bug

- **Location:** `bobs-org/bob-mac-capture Tests/CaptureCoreTests/ProjectTaskMovePickerPresentationTests.swift:testResponseDecodesMoveHeader`

Inspect master c2b7db2 lines 158-163 and Package.swift; CI run https://github.com/bobs-org/bob-mac-capture/actions/runs/42405431372 job 128501989160 logs the fixture-missing skip at 2026-11-07T19:26:27Z.

The green suite reports one skipped test and supplies no response-decoding coverage from this named test.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rw: Replace the always-skipped bob-mac-capture move-header decoding test [ready]"]
```
