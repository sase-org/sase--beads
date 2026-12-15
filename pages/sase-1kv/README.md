# Bead: sase-1kv — Retire claude\_explicit\_instructions

[Bead Pages](../README.md) / sase-1kv

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `claude_explicit_instructions`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.7` · **Size:** small
**Created:** 2026-10-13 23:43:41 EDT

## Flag

- **Key:** `claude_explicit_instructions`
- **Remove by date:** `2027-01-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Deliver Claude root and helper instruction bundles through explicit system-prompt files.

---

\## Feature flag `claude_explicit_instructions` · sunset

- **On:** Deliver the Claude root bundle through --append-system-prompt-file and the helper bundle through --append-subagent-system-prompt-file, exclude SASE-owned root and home instruction files by exact path, and turn auto-memory off.

- **Off:** Restore E1's after-state: inline --append-system-prompt single-turn directive, packaged helper template plus PreToolUse guard, native CLAUDE.md/AGENTS.md discovery, and Claude auto-memory unchanged.


**Remove when:** After at least 7 days of this provider's explicit runs on every execution host: sase instructions readout shows explicit-run misses no more than 2 points above the attached pre-cutover baseline; there are zero non-declared fallbacks; instructions.conformance is OK. Then delete the Off branch.


Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-15T10:53:31Z · 10i--code] Corrected athena readout after host-evidence handoff classification (checkout implementing plan:202610/e3_live_verification_defects.md). Host: athena. Generated 2026-10-15T10:50Z.

Claude miss rates (non-research):
- Pre-cutover 2026-09-10T00:00:00Z..2026-10-05T00:00:00Z, mode none: ≤2/777 (0%)
- Mid 2026-10-06T00:00:00Z..2026-10-14T10:35:06Z, mode legacy: ≤0/110 (0%)
- Post-cutover since 2026-10-14T10:35:00Z, mode explicit: ≤0/9 (0%)

The sase-1ko baseline attachments (notes #5, #6, #12, #13) predate this fix and overcount misses for providers whose final handoff call is not recorded in tool_calls.jsonl. Claude records that call, so its rates moved little. Three JSON files of the corrected windows are attached to sase-1kt. Flag state unchanged.

## Lineage

```mermaid
flowchart TD
    n0["sase-1kv: Retire claude_explicit_instructions [open]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10i--code][1] | Need flag bead context before appending corrected readout note | 1 |
| read-by | [agent:sase-1ko.7][2] | Recover the already-created Claude sunset flag without creating a duplicate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.10i.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ko.7/README.md

<!-- sase:referenced-by:end -->
