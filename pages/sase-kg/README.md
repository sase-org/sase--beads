# Bead: sase-kg — Route all artifact marker writes through an atomic-replace helper, then add the directory-mtime gate to index revalidation

[Bead Pages](../README.md) / sase-kg

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k3.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-k3.6/README.md) · **Size:** large
**Created:** 2026-08-12 14:41:38 EDT · **Closed:** 2026-08-14 10:45:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1hc][1] | Canceled broader task to route artifact marker writes through an atomic-replace helper; this bug is the readiness-barrier case (ready.json plus fail-open reader) that sase-kg did not cover |
| related | [bead:sase-1yj][2] | Canceled August task to route agent marker writes through one atomic-replace helper; this bead covers the same writers but starts from temp-name collisions |
| related | [bead:sase-kh][3] | the directory-mtime gate it proposes would make the background reconcile ~13x cheaper per row, which changes (but does not remove) the cost case for pruning. Whichever lands second should re-measure rather than assume this bead's stated... |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hc/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yj/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kh/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-k3.6 (land phase of epic sase-k3, ACE startup critical path); named as follow-up 2 in plans:202608/ace_startup_critical_path.md.

Epic sase-k3 phase sase-k3.4 gave ACE's Tier-1 artifact-index query a 'cached' freshness policy so startup and auto-refresh skip hidden-row repair and per-row marker revalidation, and left one coalesced revalidating reconcile running after first paint on a long cadence. That reconcile still recomputes MarkerSignatures for every row: ~13 syscalls per artifact directory (8 marker stats, one read_dir, plus a stat per prompt_step_*.json).

Research report __b proposed gating each row on a single directory mtime, turning that into 1 syscall per row. The sase-k3 plan measured that gate to be UNSOUND at HEAD and deliberately did not land it: an in-place open(path, "w") rewrite of an existing marker does not move the parent directory's mtime, and SASE has such writers.

Confirmed at master 1f388edee:
- src/sase/axe/runner_artifacts.py:276 — write_done_marker writes done.json through a plain open(done_path, "w").
- src/sase/axe/run_agent_helpers_artifacts.py — read-modify-write helpers update agent_meta.json in place.
- Atomic helpers already exist to model on, e.g. src/sase/axe/agent_meta.py:16 write_agent_meta_atomic.

The plan re-counted against the live tree: 1,535 of 6,740 artifact directories (22.8%) already hold a marker newer than their own directory — 1,501 agent_meta.json, 51 done.json, 31 prompt_step_*.json, 30 workflow_state.json, 1 waiting.json. So the gate would silently skip revalidating nearly a quarter of the tree today.

Scope:
1. Route every artifact marker write (done.json, agent_meta.json, workflow_state.json, waiting.json, prompt_step_*.json) through an atomic write-temp-then-os.replace helper, so a marker mutation always moves its parent directory's mtime.
2. Only then add the directory-mtime gate to the revalidating path in sase-core (crates/sase_core, agent_scan/index.rs refresh_stale_rows / select_records), turning the background reconcile from ~4,700 x ~13 syscalls into ~4,700 x 1.

MANDATORY test, called out explicitly by the proposing plan: rewriting an existing marker in place must still trigger repair. That is the assertion that would have caught the unsoundness, and it must ship with the gate.

Work in sase-core through /sase_repo (sase repo open sase-core) and read that repo's AGENTS.md first: release-plz owns versions, do not hand-edit Cargo.toml versions or the sase-core-rs pin in pyproject.toml, and verify with sase-core's own 'just check'.

## Notes

[2026-08-14T14:45:51Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are all sase-k3 land-phase follow-ups on a path the epic already fixed -- first paint no longer pays persisted diff-badge classification, hidden-row repair, or the double ProjectSpec parse. What is left here is refinement (import-graph diet, marker atomic-replace + mtime gate, persisting badge classification, cold-cache re-measurement, attributing the loader 'disk' stage), none of it a correctness defect and none with an independent reporter. The one member of this group kept open is sase-kh: hidden index rows are the growth mechanism that makes ACE startup worse every week, and the live store is now 107 MB. Re-file with a +1 and a fresh measurement if any of these becomes the dominant startup cost again.

## Lineage

```mermaid
flowchart TD
    n0["sase-kg: Route all artifact marker writes through an atomic-replace helper, then add the directory-mtime gate to index revalidation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.40.final][1] | Check whether it already covers non-atomic ready.json writes found in research.40 | 1 |
| read-by | [agent:research.6p.plan--code][2] | Check overlap with the atomic-write family | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.40.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md

<!-- sase:referenced-by:end -->
