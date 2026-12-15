# Bead: sase-yc — Retire provider\_usage\_metrics

[Bead Pages](../README.md) / sase-yc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `provider_usage_metrics`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-y5.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-y5.3/README.md) · **Size:** small
**Created:** 2026-09-08 05:51:37 EDT · **Closed:** 2026-09-09 05:58:46 EDT

## Flag

- **Key:** `provider_usage_metrics`
- **Remove by date:** `2026-12-07`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Beta gate for subscription usage probes and the optional provider usage hook.

---

\## Feature flag `provider_usage_metrics` · beta

- **On:** Subscription usage probes, the optional plugin usage hook, and usage_metrics configuration run so collectors can gather allowance windows.
- **Off:** Usage probes, isolated workers, and passive observation writes stay off; existing provider invoke paths and plugins that omit the new hooks are unchanged.

**Remove when:** The usage-release phase deletes the Off branch, makes the On path unconditional, and keeps the durable llm_provider.usage_metrics.enabled preference.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-09T09:58:46Z · sase-y5.land] provider_usage_metrics flag fully removed by commit 1cad7ed16 (sase-y5.11): Off branch deleted, On branch unconditional, registry entry removed from src/sase/feature_flags/registry.py, config/schema/docs cleaned. Verified zero provider_usage_metrics references remain in the repo (grep of src/, tests/, docs/, Justfile). Closed by the sase-y5 land agent because the removing change landed without closing this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-yc: Retire provider_usage_metrics [closed]"]
```
