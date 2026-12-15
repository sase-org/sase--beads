# Bead: sase-14a — Agents header view hint goes stale when the view picker closes without a change

[Bead Pages](../README.md) / sase-14a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-12z.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-12z.5.land/README.md) · **Size:** small
**Created:** 2026-09-20 12:26:09 EDT · **Closed:** 2026-09-21 15:03:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12z.5][1] | Epic sase-12z.5 worked around this in tests/ace/tui/visual/_ace_agents_png_snapshot_helpers.py (choose_agent_metadata_view refreshes the info panel); remove that workaround once the picker dismiss callback refreshes the hint. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12z/sase-12z.5.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-12z.5.2 as a PROPOSED FOLLOW-UP while integrating the metadata-only Agents default with the visual corpus; forwarded by the sase-12z.5 land agent on 2026-09-20.

---

\## Bug

- **Location:** `src/sase/ace/tui/ Agents view picker dismiss path (_refresh_agent_view_surfaces is not called on no-change or Esc)`

On the ACE Agents tab, press `p` to open the agent view picker, then either choose the
layout that is already current or dismiss the picker with Esc. The `[view: ... (p)]` hint
in the Agents header is not repainted, because both of those paths skip
`_refresh_agent_view_surfaces`. A countdown tick that fires while the modal is open drops
the hint entirely, and it stays missing until the next tick repaints the header.


Cosmetic for users (a stale or briefly missing header hint), but it is a real source of
visual-test flakiness: phase sase-12z.5.2 had to work around it in
`tests/ace/tui/visual/_ace_agents_png_snapshot_helpers.py` by making
`choose_agent_metadata_view` refresh the info panel itself, rather than relying on the
picker. The product fix is to refresh the info panel from the picker's dismiss callback so
every picker exit path repaints the hint; the test-side workaround can then be removed.

## Notes

[2026-09-21T19:03:13Z · sase-14n.land] Verified by the sase-14n land agent at master 87c604833. b3550b56e repaints the Agents header view hint from the picker's dismiss callback on every exit path, including Esc (result None), and removes the choose_agent_metadata_view info-panel workaround from tests/ace/tui/visual/_ace_agents_png_snapshot_helpers.py. tests/ace/tui/test_agent_view_picker.py passes. A full just test-visual shows no Agents view-hint drift (969 passed; the lone failure is unrelated sase-151).

## Lineage

```mermaid
flowchart TD
    n0["sase-14a: Agents header view hint goes stale when the view picker closes without a change [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->
