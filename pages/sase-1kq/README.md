# Bead: sase-1kq — Artifacts split spacer grows from 8 to 33 cells at 140 columns

[Bead Pages](../README.md) / sase-1kq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.109--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.109.md) · **Size:** medium
**Created:** 2026-10-13 19:17:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16o][1] | This task was found during screenshot review; sase-16o tracks a separate stale launch-context/link-rail golden batch, not the spacer sizing behavior. |
| related | [bead:sase-1g2][2] | Both touch launch_context_bar.py, but this task is deterministic Artifacts spacer sizing while sase-1g2 tracks an Agents-row layout flake. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16o/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/ace/tui/widgets/launch_context_bar.py::ArtifactsHeader.fit_launch_context_bar`

Open the TUI at 140 columns, switch to Artifacts, and let the launch-context row settle. Inspect `#artifacts-split-spacer`: it expands from the 8-cell base to 33 cells when the header-width threshold is met. The spacer is intended to mirror the 8-cell split badge; this extra width shifts the centered sub-tab strip at wide sizes. The sizing branch computes `mirror = badge_width + bar.content_cells` and assigns it whenever `header_width >= needed`.

The regression should cover the 140-column boundary and verify the spacer stays consistent with the split badge so the tab strip remains centered.

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/launch_context_bar.py::ArtifactsHeader.fit_launch_context_bar`

At 140 columns, open the TUI, switch to Artifacts, wait for the launch-context row to settle, and inspect #artifacts-split-spacer: it grows from 8 to 33 cells.

The Artifacts sub-tab strip is miscentered on wide terminals.

## References

- file:explicit:d9b13553bc8190d875192d27

## Lineage

```mermaid
flowchart TD
    n0["sase-1kq: Artifacts split spacer grows from 8 to 33 cells at 140 columns [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:109--2][1] | Verify the assigned screenshot follow-up bead remains READY and retains its source evidence and related links. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.109.md

<!-- sase:referenced-by:end -->
