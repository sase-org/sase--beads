# Bead: sase-c6 — Revisit recurring ACE PNG snapshot drift

[Bead Pages](../README.md) / sase-c6

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** medium
**Created:** 2026-07-31 09:54:44 EDT · **Closed:** 2026-07-31 10:18:44 EDT

## Description

Follow-up to canceled sase-bl: the broad ACE PNG baseline/runtime drift continues. While verifying sase-bo, just test passed all 24,775 non-visual tests but failed 53 visual snapshots. Representative failures reproduce serially and match sase-bl's evidence exactly: agents_renamed_generic_family_root_120x40 differs by 13.204918%; config_center_plugins_loading_120x40 differs by 0.630832%; a models-panel snapshot differs by 0.005985%. Diagnose the shared visual baseline/runtime drift and update code, renderer setup, or only confirmed-intentional goldens.

## Notes

[2026-07-31T13:54:55Z · bryanbugyi34@gmail.com] Recurrence verified on 2026-07-31 after sase-bl was canceled: three representative failures reproduce in a serial -m visual run, so this is not only xdist contention.

## References

- [bead:sase-bl](https://github.com/sase-org/sase--beads/blob/main/pages/sase-bl/README.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-c6: Revisit recurring ACE PNG snapshot drift [closed]"]
```
