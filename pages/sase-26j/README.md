# Bead: sase-26j — sase-core: JSON timestamps read back can differ in the last bit from the ones just written

[Bead Pages](../README.md) / sase-26j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 04:19:36 EST

## Description

Proposed by phase `sase-262.1.5` (note 1) and confirmed while landing epic `sase-262.1`. The epic did not cause it.

A provider disable that SASE writes and then reads back can differ in the last bit of its timestamps. In an isolated home, 16 of 200 `disable_provider("claude", 900.0)` calls returned a `created_at` that did not equal the one from `get_active_provider_disables()` (1798449501.8149981 against 1798449501.814998). The phase saw 39 of 200.

**Root cause.** The file is right and the read is wrong. In all 16 cases the JSON on disk held the exact original value. sase-core uses `serde_json` without its `float_roundtrip` feature (`Cargo.toml`, `sase_workspace_hack/Cargo.toml`), and without it parsing can be off by one unit in the last place.

**Why it matters.** Records that were just written do not equal the same records read back, so every caller has to know about it. Hand over in Launch Control is safe because it compares records that were both read back. `usage/pacing_alerts.py` rounds reset times to work around it. `sase-ob` fixed one test that hit it.

**Suggested fix.** Turn on `float_roundtrip` for `serde_json` in sase-core, regenerate the hakari crate, and add a round-trip test for the disable store. Check the parse cost on the large snapshot readers first, since the feature makes float parsing slower.

---

\## Bug

- **Location:** `sase-core Cargo.toml (serde_json without float_roundtrip), seen through provider_disable_set_relative`

In a scratch SASE_HOME, call disable_provider('claude', 900.0) 200 times and compare created_at with get_active_provider_disables(). 16 of 200 differ, and the file holds the exact value each time.

## Lineage

```mermaid
flowchart TD
    n0["sase-26j: sase-core: JSON timestamps read back can differ in the last bit from the ones just written [open]"]
```
