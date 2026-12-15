# Bead: sase-12m — Retire service\_host

[Bead Pages](../README.md) / sase-12m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `service_host`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11y.4.md) · **Size:** small
**Created:** 2026-09-18 04:31:24 EDT · **Closed:** 2026-09-20 15:11:15 EDT

## Flag

- **Key:** `service_host`
- **Remove by date:** `2026-12-17`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Gate the per-machine SASE service host and scheduler ownership handover while the service platform phases land.

---

\## Feature flag `service_host` · beta

- **On:** The service host owns configured machine service procs and the scheduler control CLI routes through it.
- **Off:** Service host commands fail with an opt-in diagnostic and existing axe lifecycle commands keep their legacy behavior.

**Remove when:** The service host, scheduler handover, platform unit integration, and Services tab are complete and verified so the legacy off branch can be deleted.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-20T19:11:15Z · sase-11y.10.1.2] Removed with sase-11y.10.1.2: FeatureFlag.service_host enum member, its registry definition, and its generated schema property are deleted (just sync-feature-flags-schema); every gate that read it is gone (scheduler handler, service control plane + service_handler, service platform blockers, init, doctor, mobile gateway, TUI collector/render/actions/widgets/modals) and the former On branch now runs unconditionally. Legacy scheduler Off branches (_handle_legacy_scheduler, scheduler restart --verify-timeout / stop --force) and the TUI direct axe start/stop/restart path are deleted. Verified an unregistered SASE_FEATURE_FLAGS key stays a warning: SASE_FEATURE_FLAGS='{"service_host": true}' sase flag list and sase service status both exit 0 (flag list prints 'warning: unknown feature flag service_host ignored').

## Lineage

```mermaid
flowchart TD
    n0["sase-12m: Retire service_host [closed]"]
```
