# Bead: sase-22l — Fix the most pressing defects behind the last day of task beads

[Bead Pages](../README.md) / sase-22l

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.land`
**Created:** 2026-12-21 17:55:09 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_pressing_recent_task_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md

<!-- sase:links:end -->

## Description

Master CI is green again, Rust builds and sase update work on every host, and the scheduler jobs that filed error digests in the 24-hour window stop failing, with every task bead those defects produced closed with evidence.

## Notes

[2026-12-21T23:31:02Z · toobig-bi.snipstop_facade.0] DISCOVERED ISSUE: Independent reproduction on toobig-bi.snipstop_facade.0 after splitting src/sase/core/snipstop_facade.py. ToolRun edaf341214ad2f0feb072166194b9de0 (sase tool run check) at HEAD 24c6419558 failed only at lint (symvision) with the same five unused-public names master-green already owns: EvidenceResolver in src/sase/sdd/evidence_resolution.py; default_tracking_tip and path_at_tip in src/sase/sdd/evidence_resolution_documents.py; projected_detail_row_version in src/sase/ace/tui/actions/agents/_display_detail_projected.py; provider_badge_markup in src/sase/ace/tui/modals/_plan_approval_view_verdict.py. The split tree touches only snipstop_facade.py plus new _snipstop_models.py, snipstop_catalog.py, and snipstop_mutations.py. The two ACE names also corroborate sase-21y. Did not create a new task.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-22l.1](sase-22l.1.md) | Clear every deterministic failure on the master tip | ✓ closed | small | 2026-12-21 | 1 | 2 |
| [sase-22l.2](sase-22l.2.md) | Stop a broken sccache server from failing Rust builds | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [sase-22l.3](sase-22l.3.md) | Release the code-swap lock once a strand escalation has launched | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-22l.4](sase-22l.4.md) | Find just and cargo when sase update runs over non-login SSH | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [sase-22l.5](sase-22l.5.md) | Fix the replayed-launch error and the escalation job timeouts | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-22l: Fix the most pressing defects behind the last day of task beads [in_progress]"]
    n1["sase-22l.1: Clear every deterministic failure on the master tip [closed]"]
    n2["sase-22l.2: Stop a broken sccache server from failing Rust builds [closed]"]
    n3["sase-22l.3: Release the code-swap lock once a strand escalation has launched [closed]"]
    n4["sase-22l.4: Find just and cargo when sase update runs over non-login SSH [closed]"]
    n5["sase-22l.5: Fix the replayed-launch error and the escalation job timeouts [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-22l.1.md) | [sase-22l.1](sase-22l.1.md) | 2 |
| [bbugyi200.athena.sase-22l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md) | [sase-22l.2](sase-22l.2.md) | 0 |
| [bbugyi200.athena.sase-22l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.3/README.md) | [sase-22l.3](sase-22l.3.md) | 1 |
| [bbugyi200.athena.sase-22l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.4/README.md) | [sase-22l.4](sase-22l.4.md) | 1 |
| [bbugyi200.athena.sase-22l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.5/README.md) | [sase-22l.5](sase-22l.5.md) | 1 |
| [bbugyi200.athena.sase-22l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.land/README.md) | [sase-22l](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a0663e4`](https://github.com/sase-org/sase/commit/a0663e443df5d70d502b5746f18b658e36cf2082) | fix(master): begin deterministic failure cleanup | [sase-22l.1](sase-22l.1.md) | 2026-12-21 18:02:06 EST |
| sase | [`50f51e3`](https://github.com/sase-org/sase/commit/50f51e322bb7efd067ddcfdc2eee9b4b6119f449) | fix(master): keep the evidence resolver private and trim scheduler docs | [sase-22l.1](sase-22l.1.md) | 2026-12-21 18:47:37 EST |
| sase | [`db8f59f`](https://github.com/sase-org/sase/commit/db8f59fbe7ad0bc375db95fa0603ce3d8e59dd7f) | fix(run): release the code-swap lock once a guarded launch ends | [sase-22l.3](sase-22l.3.md) | 2026-12-21 19:22:21 EST |
| sase | [`f8bfe72`](https://github.com/sase-org/sase/commit/f8bfe724cd8445aa4db68b28ba1c412781fe0bdc) | fix(update): find just and cargo when updating over non-login SSH | [sase-22l.4](sase-22l.4.md) | 2026-12-21 19:29:49 EST |
| sase | [`9fd9437`](https://github.com/sase-org/sase/commit/9fd9437c64f81b11c4d0120983a123cfad062352) | fix(escalation): stop replayed-launch errors and escalation job timeouts | [sase-22l.5](sase-22l.5.md) | 2026-12-21 20:24:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.2][1] | Need parent epic and original cache-failure task bead before probing or editing | 1 |
| read-by | [agent:toobig-bi.snipstop_facade.0][2] | Need whether master-CI epics caused the SDD unused-public leftovers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-bi.snipstop_facade.0/README.md

<!-- sase:referenced-by:end -->
