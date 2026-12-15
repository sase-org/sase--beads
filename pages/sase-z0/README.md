# Bead: sase-z0 — Retire link\_events

[Bead Pages](../README.md) / sase-z0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `link_events`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yy.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yy.4.md) · **Size:** small
**Created:** 2026-09-09 14:46:15 EDT · **Closed:** 2026-09-10 20:15:17 EDT

## Flag

- **Key:** `link_events`
- **Remove by date:** `2026-12-08`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Publish artifact-link mutations through immutable link event objects.

---

\## Feature flag `link_events` · beta

- **On:** Artifact-link writers enqueue or publish immutable link event objects through hidden machine-owned document stores instead of dirtying agent-checkout link indexes.
- **Off:** Artifact-link writers keep the current legacy index-writing and outbox projection behavior.

**Remove when:** The event lane has soaked through the artifact-link cutover epic with both-state writer, hidden-clone, and retry coverage, so the legacy index-writing branch can be deleted.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-11T00:15:17Z · sase-yy.8.5] Verified: registry entry for link_events is already removed (sase flag show link_events: unknown feature flag) and no Off-branch/conditional code references it (grep across src/ for link_events shows only the event-publication call sites, no flag registry or branch). The artifact-link event lane has soaked through the sase-yy.8 repair phases (producer identity, publication durability, event reconciliation, cutover recovery) with acceptance coverage extended in sase-yy.8.5: real production-producer identity freezing, a genuine killed-process object-installation recovery test, real separate agent-checkout/hidden-store CLI mutation-path tests, a multi-root cutover-resume-after-partial-marker-failure test, and a v1-outbox-preservation regression test. tools/check_feature_flags rule 8 was failing just check because the bead had no registry definition; closing it is the correct resolution since the flag was already fully removed, not re-added.

## Lineage

```mermaid
flowchart TD
    n0["sase-z0: Retire link_events [closed]"]
```
