# Bead: sase-1g9 — Retire strict\_macro\_input\_types

[Bead Pages](../README.md) / sase-1g9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `strict_macro_input_types`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.1.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g4.1.1.3/README.md) · **Size:** small
**Created:** 2026-10-04 19:21:45 EDT · **Closed:** 2026-10-10 05:53:21 EDT

## Flag

- **Key:** `strict_macro_input_types`
- **Remove by date:** `2027-01-02`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Unknown macro input type names are a per-macro load error with suggestions.

---

\## Feature flag `strict_macro_input_types` · sunset

- **On:** Unknown macro input type names are a per-macro load error with suggestions.
- **Off:** Unknown macro input type names silently resolve to line, as they did before this flag.

**Remove when:** No maintained macro source still relies on an unknown type name resolving to line.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T09:53:21Z · sase-1jc.4] Authorized by epic sase-1jc phase sase-1jc.4 (retire_all_feature_flags plan). Removed strict_macro_input_types enum member + registry definition; unknown input types are unconditionally per-macro load errors with suggestions (Python fallback to line deleted; Rust resolve_input_type already strict with no fallback). Focused reg pass: test_unknown_input_type_is_always_a_per_macro_error. sase-core gate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-1g9: Retire strict_macro_input_types [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0za.f0--1][1] | Inspect the two closed feature flag beads reported by the check | 1 |
| read-by | [agent:sase-1g4.7][2] | Confirm strict_macro_input_types flag bead and thresholds exist | 2 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.4][4] | dossier for strict types | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0za.f0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g4.7/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.4/README.md

<!-- sase:referenced-by:end -->
