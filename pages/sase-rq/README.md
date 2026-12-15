# Bead: sase-rq — Retire admin\_center\_launch\_subtab

[Bead Pages](../README.md) / sase-rq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `admin_center_launch_subtab`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rp.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rp.2/README.md) · **Size:** small
**Created:** 2026-08-21 07:19:41 EDT · **Closed:** 2026-08-21 08:39:28 EDT

## Flag

- **Key:** `admin_center_launch_subtab`
- **Remove by date:** `2026-11-19`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

Expose Launch as a guarded Admin Center Config sub-tab and route Launch Control openers to it.

---

\## Feature flag `admin_center_launch_subtab` · beta

- **On:** Config exposes Launch and every Launch Control opener selects Config > Launch.
- **Off:** Config retains its current five children and every Launch Control opener pushes the standalone ModelsPanel.

**Remove when:** Behavioral parity, busy-write safety, status refresh, responsive visuals, navigation, and full verification pass.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-21T12:39:28Z · sase-rp.land] Verified admin_center_launch_subtab is absent from the feature-flag registry and config schema, its disabled standalone production branch is removed, all production Launch openers now route unconditionally to Admin Center Config > Launch, tools/check_feature_flags reports only this live-bead warning before closure, and focused enabled-route plus Config Launch visual coverage passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-rq: Retire admin_center_launch_subtab [closed]"]
```
