# Bead: sase-160 — test\_agents\_waiting\_unknown\_zoom\_modal\_png\_snapshot times out waiting for zoom wait-bead badges under the full visual run

[Bead Pages](../README.md) / sase-160

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-14y.land` · **Size:** large
**Created:** 2026-09-21 19:56:47 EDT · **Closed:** 2026-09-25 08:32:48 EDT

## Description

Zoom-modal wait-bead badges intermittently never render before the wait deadline in full visual runs; passes on targeted rerun.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_waiting.py::test_agents_waiting_unknown_zoom_modal_png_snapshot`
- **Repro:** `just test-visual`

Proposed by sase-14y.2 (PROPOSED FOLLOW-UP note #1, 2026-09-21T07:37Z) and routed by the sase-14y land agent.
The zoom modal's wait-bead badges never appeared before the wait timeout in a full visual run;
reproduced identically on the pristine tree (not caused by sase-14y). Independently, sase-151's
description (agent 1c, full run at master 42acc2979) reports a "waiting zoom modal timeout" that
passed on targeted rerun — i.e. full-run failure, isolated pass. Fail rate unmeasured.

## Notes

[2026-09-22T00:01:34Z · sase-14y.land] RELATED: sase-151 — observed in the same full visual runs; sase-151's description mentions this zoom-modal timeout.

[2026-09-25T12:32:48Z · sase-17d.land] Superseded by epic sase-17d: the Z zoom modal was deleted by the deck cutover (sase-17d.10.1.2) and test_agents_waiting_unknown_zoom_modal_png_snapshot plus its golden were deleted by sase-17d.10.1.4.2 (a674dc91f1), replaced by test_agents_waiting_unknown_detail_header_png_snapshot. The test no longer exists at 8fd6a054fd. Verified by sase-17d.land.

## Lineage

```mermaid
flowchart TD
    n0["sase-160: test_agents_waiting_unknown_zoom_modal_png_snapshot times out waiting for zoom wait-bead badges under the full visual run [closed]"]
```
