# Bead: sase-102 — Retire monitor\_continuation\_records

[Bead Pages](../README.md) / sase-102

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `monitor_continuation_records`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zl.13.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zl.13.10.md) · **Size:** small
**Created:** 2026-09-12 17:08:30 EDT · **Closed:** 2026-10-10 14:22:47 EDT

## Flag

- **Key:** `monitor_continuation_records`
- **Remove by date:** `2026-12-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

New monitor starts persist versioned continuation records, frozen outcome policy, checkpoints, and durable delivery/adoption state for production continuation routing.

---

\## Feature flag `monitor_continuation_records` · sunset

- **On:** New monitor starts persist versioned continuation records, frozen outcome policy, checkpoints, and durable delivery/adoption state for production continuation routing.
- **Off:** New monitor starts use the legacy monitor writer and launcher path without publishing versioned continuation records; already-written v1 records remain readable with their stored semantics.

**Remove when:** Ancestry, evidence, delivery, completion, budget recovery, and representative task-evaluation gates pass on the production route and known callers have migrated from the legacy writer/launcher branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T18:22:47Z · sase-1jc.9] Authorized by epic sase-1jc retire-all-flags plan (phase monitor-records): all-enabled behavior was already the default and is now unconditional. Removed FeatureFlag.monitor_continuation_records enum member and registry definition, new-start flag selection (monitor_continuation_records_enabled), the legacy writer/start branch in monitor start flow/launch, the versioned-controls rejection helper, and the capture env fallback; new starts always persist records_v1 protocol, frozen policy, checkpoints and delivery state. Retained persisted protocol/sentinel dispatch (monitor_continuation_records_enabled_for_meta) for settlement, follow-up, resume and recovery of existing/legacy monitors. Regenerated sase.schema.json; updated docs/monitors.md and docs/configuration.md. Verified: tests/monitor + tests/continuation focused suites pass (554 passed; reworked rollout tests now prove unconditional v1 starts and legacy-protocol retention without flag overrides). The single failure in test_monitor_proc_facade (incident_save_chat_history_crash) reproduces identically on the clean base tree.

## Lineage

```mermaid
flowchart TD
    n0["sase-102: Retire monitor_continuation_records [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9b][1] | Check whether the missing artifact-link endpoint beads exist (audit section 5 triage) | 1 |
| read-by | [agent:sase-1j6.10.land--1][2] | investigate closed flag bead lint failure | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.9][4] | Phase sase-1jc.9 needs the monitor_continuation_records dossier scope and removal rule | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.10.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.9/README.md

<!-- sase:referenced-by:end -->
