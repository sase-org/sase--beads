# Bead: sase-1j0 — Retire autonomy\_record\_only

[Bead Pages](../README.md) / sase-1j0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `autonomy_record_only`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ip.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ip.4/README.md) · **Size:** small
**Created:** 2026-10-09 08:11:33 EDT · **Closed:** 2026-10-10 16:39:11 EDT

## Flag

- **Key:** `autonomy_record_only`
- **Remove by date:** `2027-01-07`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Only agent_meta.autonomy carries %auto state.

---

\## Feature flag `autonomy_record_only` · sunset

- **On:** Only agent_meta.autonomy carries %auto state.
- **Off:** Legacy keys also written.

**Remove when:** No consumer reads legacy keys.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T20:39:11Z · sase-1jc.11] Retired autonomy_record_only per epic sase-1jc user authorization (clean slate, all-enabled behavior). Removed record_only(); record_meta_patch/apply_record_meta_patch/retune_meta_record unconditionally write only agent_meta.autonomy; SASE_AGENT_AUTO_APPROVE export removed. Legacy read projection, plan-flow marker, Rust-owned evaluation, and toggle/revive/launch inheritance preserved. Autonomy contract and record suites reworked to record-only writes and passing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1j0: Retire autonomy_record_only [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.mus][1] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1jc.11][2] | Need dossiers for runtime-controls retirement | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.11/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
