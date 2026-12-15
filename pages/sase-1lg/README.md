# Bead: sase-1lg — Show derived clan wave placement in sase agent show and editor agent-list entries

[Bead Pages](../README.md) / sase-1lg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1lc.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lc.land.md) · **Size:** large
**Created:** 2026-10-15 23:18:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1lc][1] | Builds on sase-1lc's clan wave projection; wait for its child-epic wire realignment to land |
| related | [bead:sase-vx][2] | Both extend the agent-list entry builder in src/sase/integrations; coordinate field additions |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lc/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vx/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by sase-1lc.7 (PROPOSED FOLLOW-UP notes #5 and #6, merged here because they
share one root: clan wave placement is only consumed by the TUI). Both items are v2
non-goals in the epic plan `plan:202610/clan_waves_in_agents_tab.md`:

- "A wave line in `sase agent show`."
- "Wave fields in the editor integration (`src/sase/integrations/_agent_list_entry_build.py`)."

Epic sase-1lc derives clan waves in sase-core (`project_clan_waves`, binding
`sase_core_rs.project_clan_waves`) and shows them only in the Agents tab. The CLI and
the editor integration (sase-nvim via `sase agent list` entries) cannot tell a user which
wave a clan member is in, whether a clan is layered, or what a member waits on.

Proposal: expose the derived wave placement (wave number / seal / unresolved, and the
in-clan predecessors) on non-TUI surfaces: a `Wave:` line in `sase agent show` for clan
members of layered clans, and optional wave fields on agent-list entries for editor
integrations. Reuse the sase-core projection; do not re-derive waves in Python (see the
Rust core backend boundary rule).

Dependency: sase-1lc's landing found that the current core wire returns only partial
layout data (Python still derives rank, the layered flag, and the ghost split) and is
realigning it in a child epic of sase-1lc. Build on the realigned wire once that lands.

---

\## Feature proposal

Add a Wave line to sase agent show for members of layered clans and optional wave fields on agent-list entries for editor integrations, reusing the sase-core project_clan_waves projection.

Listed as v2 non-goals of epic sase-1lc, which scoped clan waves to the Agents tab only.

## Lineage

```mermaid
flowchart TD
    n0["sase-1lg: Show derived clan wave placement in sase agent show and editor agent-list entries [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lc.8.land--2][1] | Confirm follow-up attribution before parent close | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lc.8.land.md

<!-- sase:referenced-by:end -->
