# Bead: sase-15y — agents\_neighbors PNG snapshots fail fix-tui-screenshots determinism verify under load

[Bead Pages](../README.md) / sase-15y

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-14y.land` · **Size:** large
**Created:** 2026-09-21 19:54:24 EDT · **Closed:** 2026-10-30 04:43:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14w][1] | Same host-load PNG determinism-verify race class in Agents-tab snapshots, different tests |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14w/README.md

<!-- sase:links:end -->

## Description

Agents-tab neighbors PNG scenes pass the first capture but disagree on determinism verify under host load.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_neighbors.py::test_agents_lane_neighbors_above_sase_context_png_snapshot`
- **Repro:** `just fix-tui-screenshots -- tests/ace/tui/visual/test_ace_png_snapshots_agents_neighbors.py`

Proposed by sase-14y.2 (PROPOSED FOLLOW-UP notes #2/#3, 2026-09-21T12:07Z) and routed by the sase-14y land agent.
During `just fix-tui-screenshots` runs for the launch-context cluster, the agents_neighbors scenes
(`above_sase_context`, plus a `modal_dismissed_descendant` scene that no longer exists on master)
passed their first capture but failed determinism verification (`verify_hash_mismatch`); the same
failure reproduced on a pristine tree, so it is not caused by sase-14y. Fail rate not measured;
observed under a loaded host with other agents running. Related to, but distinct from, sase-14w
(different tests and symptom, same verify mechanism) and sase-14b (live neighbor state in
agents_fleet). Note: the sase-14q top-bar proc-chip fix landed 2026-09-21T14:07Z, after this
observation — first check whether the flake persists on current master.

## Notes

[2026-09-22T00:00:54Z · sase-14y.land] RELATED: sase-14b (live neighbor/active-agent state in agents_fleet golden under host load) — same capture race class. Typed link add failed with 'Issue not found: sase-14b' during artifact-link publication.

[2026-10-30T08:43:05Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-15y: agents_neighbors PNG snapshots fail fix-tui-screenshots determinism verify under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.6.land--3][1] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
