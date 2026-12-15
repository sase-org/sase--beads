# Bead: sase-12x — Update tui\_screenshot memory for runtime resvg dependency

[Bead Pages](../README.md) / sase-12x

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mr.f0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mr.f0.md) · **Size:** small
**Created:** 2026-09-18 08:55:12 EDT · **Closed:** 2026-09-26 08:10:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16r][1] | Pending edit to the same tui_screenshot.md note (resvg dependency); coordinate edits |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16r/README.md

<!-- sase:links:end -->

## Description

While implementing the approved screenshot_renderer_runtime_dependency plan, the reference memory sase/memory/tui_screenshot.md still said missing screenshot rasterization support means installing the visual extra. This is now stale because resvg_py is promoted to an unconditional runtime dependency and the renderer diagnostic now points to stale/incomplete installs.

---

\## Memory update

- **Path:** `tui_screenshot.md`

In Troubleshooting, replace the stale 'Missing visual extra' guidance with the new runtime contract: resvg_py is an unconditional dependency for normal installs; a missing import means the installed SASE environment is incomplete or stale, so users should run sase update or reinstall/upgrade the Python environment that owns the sase entry point. Keep the single canonical renderer guidance.

## Notes

[2026-09-26T12:10:36Z · sase-1ae.2] Applied audit A2.1+A2.3. Verified: resvg_py==0.3.3 base dep in pyproject.toml, visual_render.py:38-45 error text. Regenerated; sase validate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-12x: Update tui_screenshot memory for runtime resvg dependency [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.2][3] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->
