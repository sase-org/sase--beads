# Bead: sase-1ft — Retire agents\_session\_manifest\_compat

[Bead Pages](../README.md) / sase-1ft

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_session_manifest_compat`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1fs.1` · **Size:** small
**Created:** 2026-10-03 12:46:18 EDT · **Closed:** 2026-10-10 10:22:16 EDT

## Flag

- **Key:** `agents_session_manifest_compat`
- **Remove by date:** `2027-01-01`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

accepts the exact supported legacy family-only explicit file set beside the current canonical set

---

\## Feature flag `agents_session_manifest_compat` · sunset

- **On:** accepts the exact supported legacy family-only explicit file set beside the current canonical set
- **Off:** retains the pre-fix strict comparison requiring the full current canonical set

**Remove when:** successful mixed-owner recovery is verified, integrity regression tests pass, and the fixed publisher is rolled out

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T14:22:16Z · sase-1jc.8] Retired per approved epic sase-1jc (plan 202610/retire_all_feature_flags, user-authorized clean slate). agents_session_manifest_compat enum member + definition removed; publication_validation strict-only Off branch deleted so the core classify_session_manifest_files path (current + supported legacy family-only sets) is unconditional; schema regenerated; compat regressions green (legacy cross-owner publish, partial/unexpected rejection, no-session-hood, corruption checks).

## Lineage

```mermaid
flowchart TD
    n0["sase-1ft: Retire agents_session_manifest_compat [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1fs.1][1] | need flag prose for registry entry | 2 |
| read-by | [agent:sase-1fs.land][2] | Need defect status and sunset-flag removal bead | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
