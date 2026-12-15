# Bead: sase-1en — Give sase memory history text output and the Memory panel History row the pager's version pill vocabulary and ≡ now marker

[Bead Pages](../README.md) / sase-1en

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ef.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ef.land.md) · **Size:** medium
**Created:** 2026-10-01 20:55:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ea][1] | Adjacent memory-history surface work (path@rev refs, side-by-side diffs, home instruction history); touches the same history surfaces |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ea/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

PROPOSED BY phase bead sase-1ef.5 (epic sase-1ef, plan plan:202610/pager_version_clarity.md §10). Render `sase memory history` text output and the ACE Memory panel History row with the same version vocabulary the pager uses: absolute vK of N numbering (hidden versions counted), the ● NOW / ◌ NOW · uncommitted / ⟲ PAST · vK of N / ✖ DELETED states, and the 'now ≡ vN' marker when the worktree, HEAD, and newest blob OIDs match (D3). Reuse the pure helpers in src/sase/pager/history/moment.py (build_moment, VersionMoment) rather than re-deriving numbering, so the CLI, panel, and pager agree. Keep render_sparkline for the panel row unless the scrubber is adopted deliberately.

Epic sase-1ef explicitly scoped itself to the pager surfaces (plan §10 Non-goals: 'sase memory history text output and the Memory panel History row keep their current look'); changing CLI output and the ACE panel is a separate surface change with its own goldens.

## Notes

[2026-10-03T09:48:56Z · sase-1ev.land] Partly implemented by epic sase-1ev (time-strip, sase-1ev.3): the ACE Memory panel History row was replaced by a pinned card head with the pager's state pill and a two-row time strip built from the pager kit (build_moment), so the panel half is done. REMAINING scope for this task: 'sase memory history' text output with the pager's vK of N / NOW / PAST / DELETED vocabulary and the now ≡ vN marker (the CLI text half). Recorded by the sase-1ev land agent; consider resizing smaller at triage.

## Lineage

```mermaid
flowchart TD
    n0["sase-1en: Give sase memory history text output and the Memory panel History row the pager's version pill vocabulary and ≡ now marker [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3c.cld][1] | Research for TUI memory history design: follow-up context | 2 |
| read-by | [agent:research.3c.final][2] | Scope of follow-up to fold into memory history TUI design | 2 |
| read-by | [agent:research.3c.grk][3] | Need follow-up beads from memory-history epic that affect TUI design | 1 |
| read-by | [agent:sase-1ev.land][4] | Absorbed-bead bookkeeping for the sase-1ev landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.land/README.md

<!-- sase:referenced-by:end -->
