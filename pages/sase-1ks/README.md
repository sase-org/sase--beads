# Bead: sase-1ks — Retire codex\_explicit\_instructions

[Bead Pages](../README.md) / sase-1ks

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `codex_explicit_instructions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.8` · **Size:** small
**Created:** 2026-10-13 23:31:56 EDT

## Flag

- **Key:** `codex_explicit_instructions`
- **Remove by date:** `2027-01-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Deliver the Codex root bundle through developer_instructions and suppress SASE native instruction duplicates.

---

\## Feature flag `codex_explicit_instructions` · sunset

- **On:** Pass the whole rendered root bundle through Codex developer_instructions, disable project docs in SASE-managed projects, suppress exact SASE-owned home instruction files, and declare the subagent slot inherits_root.
- **Off:** Use the legacy single-turn developer instruction and native discovery while applying the shadow-home allowlist.

**Remove when:** Remove the disabled branch after at least seven days of clean explicit-run readout and instruction conformance on the execution hosts.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-15T10:53:36Z · 10i--code] Corrected athena readout after host-evidence handoff classification (checkout implementing plan:202610/e3_live_verification_defects.md). Host: athena. Generated 2026-10-15T10:50Z.

Codex miss rates (non-research):
- Pre-cutover 2026-09-10T00:00:00Z..2026-10-05T00:00:00Z, mode none: ≤7/986 (1%)
- Mid 2026-10-06T00:00:00Z..2026-10-14T10:35:06Z, mode legacy: ≤0/142 (0%)
- Post-cutover since 2026-10-14T10:35:00Z, mode explicit: ≤0/45 (0%)

The previous post-cutover Codex explicit miss (≤1/44) was a successful monitor handoff whose tool_calls.jsonl never recorded `sase monitor start`. The sase-1ko baseline attachments (notes #5, #6, #12, #13) predate this fix and overcount misses for providers whose final handoff call is not recorded. Three JSON files of the corrected windows are attached to sase-1kt. Flag state unchanged.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ks: Retire codex_explicit_instructions [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10i--code][1] | Need flag bead context before appending corrected readout note | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.10i.md

<!-- sase:referenced-by:end -->
