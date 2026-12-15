# Bead: sase-tx — Retire artifact\_link\_derivation

[Bead Pages](../README.md) / sase-tx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `artifact_link_derivation`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tw.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-tw.6/README.md) · **Size:** small
**Created:** 2026-08-25 17:31:56 EDT · **Closed:** 2026-08-25 21:44:58 EDT

## Flag

- **Key:** `artifact_link_derivation`
- **Remove by date:** `2026-11-23`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

sase plan propose, sase artifact create, the sidecar commit path, and the hourly backfill sweep call the derivation module and persist its candidate `derived` artifact-link rows

---

\## Feature flag `artifact_link_derivation` · beta

- **On:** sase plan propose, sase artifact create, the sidecar commit path, and the hourly backfill sweep call the derivation module and persist its candidate `derived` artifact-link rows
- **Off:** those call sites skip derivation entirely; no `derived` rows are computed or written

**Remove when:** suggest-and-close lands with every derivation-consuming phase (derivation-hooks, citations, frontmatter-inlet) merged, so the On branch can go unconditional

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-26T01:44:58Z · sase-tw.land] Flag artifact_link_derivation was retired by epic phase sase-tw.14 (commit 7f6f936de): the Off branch is gone, derivation is unconditional at every call site, and the registry entry and schema property were removed. Verified on master 7f6f936de: no artifact_link_derivation member in src/sase/feature_flags/registry.py or src/sase/config/sase.schema.json, no artifact_link_derivation_enabled() gate left in src/, and just lint (including tools/check_feature_flags) exits 0. That phase's launch instruction allowed it to close only its own bead, so it left this as a PROPOSED FOLLOW-UP; closed here by the sase-tw land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-tx: Retire artifact_link_derivation [closed]"]
```
