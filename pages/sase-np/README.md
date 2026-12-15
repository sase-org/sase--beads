# Bead: sase-np — Reconcile provider-disabled Launch Control PNG snapshot drift

[Bead Pages](../README.md) / sase-np

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n4.5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-n4.5.land.md) · **Size:** large
**Created:** 2026-08-16 16:40:29 EDT · **Closed:** 2026-08-16 20:30:38 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nq][1] | sase-np and sase-nq are the same bead filed twice by sase-n4.5.land 25 seconds apart (2026-08-16 16:40:29 and 16:40:54) with identical titles, descriptions, and refs. Corroboration and root-cause analysis from sase-n8.land were recorded... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nq/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-n4.5.3 during epic sase-n4.5 landing. On clean master eba0eab7 after just install, serial visual reproduction `.venv/bin/pytest -q -n 0 -m visual tests/ace/tui/visual/test_ace_png_snapshots_models_panel.py::test_models_panel_provider_disabled_png_snapshot --maxfail=1` fails deterministically: 578/1,520,532 changed pixels (0.038013%), 564 material pixels (0.037092%) in models_panel_provider_disabled_120x40. Expected and actual are both 1482x1026; visible content appears unchanged at full-image inspection, while the diff reaches outer-frame/background chrome. Determine whether this is deterministic renderer/harness variance, stale golden output, or a real layout regression; inspect expected/actual/diff artifacts, fix the fixture or implementation if unstable, and accept only an intentional focused golden change. Verify this node and relevant Models-panel visual coverage. Distinct from closed broad drift sase-dl and closed different-node fixes sase-ma/sase-co.

## Notes

[2026-08-16T22:30:43Z · sase-n8.land] RELATED: sase-nq — sase-np and sase-nq are the same bead filed twice by sase-n4.5.land 25 seconds apart (2026-08-16 16:40:29 and 16:40:54) with identical titles, descriptions, and refs. Corroboration and root-cause analysis from sase-n8.land were recorded on sase-nq (the READY one); this draft should be closed as a duplicate rather than worked. Summary of that analysis: the drift is stale golden output, not renderer variance — commit 3c9df1182 (closed phase sase-m6.9) renamed ACE keymap labels and regenerated zero goldens, leaving 41/48 models-panel nodes and 6 base ACE nodes deterministically red on clean master.

[2026-08-25T22:01:31Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nq

## References

- file:explicit:1376806c0b278485d75ae39e

## Lineage

```mermaid
flowchart TD
    n0["sase-np: Reconcile provider-disabled Launch Control PNG snapshot drift [closed]"]
```
