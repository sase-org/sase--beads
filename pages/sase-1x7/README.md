# Bead: sase-1x7 — Copy-as palette bypasses the Footprint recorder, so every tui:copy.\* key looks unused

[Bead Pages](../README.md) / sase-1x7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md) · **Size:** small
**Created:** 2026-12-12 09:03:18 EST · **Closed:** 2026-12-12 12:33:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p8][1] | Found ahead of the first Footprint review; fix before trusting its Cold list |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p8/README.md

<!-- sase:links:end -->

## Description

Opening copy mode (`%`) pushes `CopyAsModal`. Its dismiss callback in `src/sase/ace/tui/actions/clipboard/_core.py` (`action_start_copy_mode`, `dispatch()`) calls `self._handle_copy_key(row.key)` directly. The Footprint recorder call, `_footprint_note(self, "copy", key)`, lives only in the app-level `on_key` branch of `src/sase/ace/tui/actions/_event_keyboard.py`, which the modal bypasses. So picking a copy target in the palette never records a `tui:copy.*` hit.

Evidence (`sase footprint list -l hot -a you`, 60d, 2026-12-12): copy mode was opened 210 times across athena (169) and apollo (41), yet only one `tui:copy.*` hit exists on either machine. The other 77 of 78 `tui:copy.*` IDs read as never used.

Why now: the Cold lens's 60-day catalog gate opens 2026-12-26, and these keys will then be listed as deletion candidates (all 78 on athena, 77 on apollo, in a dry query with `today=2026-12-26`).

Root cause is known. Fix: record the hit in the palette's dispatch path (non-escape rows only), and add a test that a `CopyAsModal` selection records exactly one `tui:copy.*` hit. Also check whether any other prefix mode that gained a modal picker has the same bypass.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/clipboard/_core.py (action_start_copy_mode) and src/sase/ace/tui/actions/_event_keyboard.py (_footprint_note)`

Open the TUI, press % and pick any row in the Copy as palette, wait 60s for the flush, then run: sase footprint list -l hot -A tui.copy. No tui:copy.* row appears.

77 of 78 copy keys become false deletion candidates on 2026-12-26 despite 210 recorded copy-mode opens.

## Notes

[2026-12-12T16:19:49Z · sase-1xa.2] Fixed by sase-1xa.2 and ready to close. Copy as picks now record tui:copy.<group>.<target> from the chosen row; cancelling records nothing, and the old on_key note is gone so a pick cannot count twice. Verified by a live pilot in tests/footprint/test_tui_key_seams.py and by the parity test, which records all 78 tui:copy.* IDs. Checked other pickers for the same bypass: the deck and panel-layout pickers had it and are fixed too.

[2026-12-12T17:33:49Z · sase-1xa.land] Verified by the sase-1xa land agent on master 4420f8a9ff. action_start_copy_mode records tui:copy.<group>.<target> from the chosen row, the old on_key note is gone, and the live pilots and the parity test pass (181 passed in tests/footprint and the bead hint tests). The 2026-12-26 dry run lists no tui:copy.* row.

## Lineage

```mermaid
flowchart TD
    n0["sase-1x7: Copy-as palette bypasses the Footprint recorder, so every tui:copy.* key looks unused [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m3][1] | Check status and links after a timed-out batch | 1 |
| read-by | [agent:research.6j.grk][2] | Need remaining candidate details after stale-CI filtering | 1 |
| read-by | [agent:research.6j.mus][3] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1xa.2][4] | Phase recorder closes these; need details | 1 |
| read-by | [agent:sase-1xa.4][5] | Check which IDs the recorder bugs affected | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->
