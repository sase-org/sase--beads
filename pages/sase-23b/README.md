# Bead: sase-23b — test\_config\_center\_flags\_narrow\_png\_snapshot sometimes times out waiting for SUNSET

[Bead Pages](../README.md) / sase-23b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.land/README.md) · **Size:** large
**Created:** 2026-12-22 12:26:01 EST

## Description

Proposed in sase-21t.3 #12. Inspect https://github.com/sase-org/sase/actions/runs/51102059476/job/157811725423 and the comment about a clipped title. Establish deterministic readiness of the narrow layout and its flags. Preserve the SUNSET assertion, deadline and golden. The archive drift from that job has a different cause.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_feature_flags.py::test_config_center_flags_narrow_png_snapshot`
- **Repro:** `TZ=UTC just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_feature_flags.py::test_config_center_flags_narrow_png_snapshot`

Full CI 51102059476 on 79afbf2898, visual-test job 157811725423 failed its first parallel attempt at the 15s SVG SUNSET wait (digest 7e8f59eebfbe), then passed after 1.75s on serial recapture within that job. The independent UTC one-worker run in sase-1zz.6.4.2 #68 had zero pixel drift for Flags.

## Lineage

```mermaid
flowchart TD
    n0["sase-23b: test_config_center_flags_narrow_png_snapshot sometimes times out waiting for SUNSET [open]"]
```
