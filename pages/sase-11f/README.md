# Bead: sase-11f — Retire axe\_routine\_job\_contract

[Bead Pages](../README.md) / sase-11f

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `axe_routine_job_contract`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11e.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11e.1/README.md) · **Size:** small
**Created:** 2026-09-15 15:24:17 EDT · **Closed:** 2026-10-10 10:22:26 EDT

## Flag

- **Key:** `axe_routine_job_contract`
- **Remove by date:** `2026-12-14`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

AXE configuration projection and public JSON use canonical routine/job names while accepted inputs still normalize to the internal AXE model.

---

\## Feature flag `axe_routine_job_contract` · sunset

- **On:** AXE configuration projection and public JSON use canonical routine/job names while accepted inputs still normalize to the internal AXE model.
- **Off:** AXE configuration projection and public JSON retain the legacy lumberjack/chop names for consumers still migrating.

**Remove when:** Maintained consumers and both-state upgrade tests have verified canonical config/output adoption, and the old projection branch can be deleted without breaking supported callers.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T14:22:26Z · sase-1jc.8] Retired per approved epic sase-1jc (plan 202610/retire_all_feature_flags, user-authorized clean slate). axe_routine_job_contract enum member + definition removed; Rust core always returns the public routine/job projection (retired wire switch accepted and ignored, verified live: contract=False still projects routines); Python always requests canonical projection; CLI job spelling always emits schema-v2, hidden chop spelling keeps schema-v1; schema regenerated; axe/config suites green.

## Lineage

```mermaid
flowchart TD
    n0["sase-11f: Retire axe_routine_job_contract [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.12][1] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
