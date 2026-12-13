# Bead: sase-1xe — Ten verified bug beads, fixed one phase at a time

[Bead Pages](../README.md) / sase-1xe

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.land`
**Created:** 2026-12-12 10:09:01 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ready_bug_beads_sequential_fix.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md

<!-- sase:links:end -->

## Description

The ten ranked ready bug beads (sase-1wz, sase-11k, sase-1x5, sase-1t4, sase-1ud, sase-1ub, sase-1so, sase-1j7, sase-1nl, sase-1cg) are fixed, regression-tested, and closed by nine phases that run strictly one after the other.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1xe.1](sase-1xe.1.md) | Private prompt captures never reach a public sidecar (sase-1wz) | ✓ closed | large | 2026-12-12 | 1 | 2 |
| [sase-1xe.2](sase-1xe.2.md) | Rust dev install replaces the extension atomically (sase-1ud) | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xe.3](sase-1xe.3.md) | Same-plan waits resolve when the producer settles (sase-11k) | ✓ closed | medium | 2026-12-12 | 1 | 2 |
| [sase-1xe.4](sase-1xe.4.md) | Long config paths no longer fail finalizer planning (sase-1t4) | ✓ closed | small | 2026-12-12 | 1 | 2 |
| [sase-1xe.5](sase-1xe.5.md) | Helper guard sees through wrapper commands (sase-1x5) | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xe.6](sase-1xe.6.md) | Dead monitors always settle exactly once (sase-1ub, sase-1so) | ✓ closed | large | 2026-12-12 | 1 | 1 |
| [sase-1xe.7](sase-1xe.7.md) | Attachment stores resolve from managed workspaces (sase-1j7) | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xe.8](sase-1xe.8.md) | Sudo runs settle when output looks like a credential (sase-1nl) | ✓ closed | medium | 2026-12-12 | 1 | 1 |
| [sase-1xe.9](sase-1xe.9.md) | A failed draft stash cancels the TUI restart (sase-1cg) | ✓ closed | small | 2026-12-12 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1xe: Ten verified bug beads, fixed one phase at a time [in_progress]"]
    n1["sase-1xe.1: Private prompt captures never reach a public sidecar (sase-1wz) [closed]"]
    n2["sase-1xe.2: Rust dev install replaces the extension atomically (sase-1ud) [closed]"]
    n3["sase-1xe.3: Same-plan waits resolve when the producer settles (sase-11k) [closed]"]
    n4["sase-1xe.4: Long config paths no longer fail finalizer planning (sase-1t4) [closed]"]
    n5["sase-1xe.5: Helper guard sees through wrapper commands (sase-1x5) [closed]"]
    n6["sase-1xe.6: Dead monitors always settle exactly once (sase-1ub, sase-1so) [closed]"]
    n7["sase-1xe.7: Attachment stores resolve from managed workspaces (sase-1j7) [closed]"]
    n8["sase-1xe.8: Sudo runs settle when output looks like a credential (sase-1nl) [closed]"]
    n9["sase-1xe.9: A failed draft stash cancels the TUI restart (sase-1cg) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.1.md) | [sase-1xe.1](sase-1xe.1.md) | 2 |
| [bbugyi200.athena.sase-1xe.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.2/README.md) | [sase-1xe.2](sase-1xe.2.md) | 1 |
| [bbugyi200.athena.sase-1xe.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.3/README.md) | [sase-1xe.3](sase-1xe.3.md) | 2 |
| [bbugyi200.athena.sase-1xe.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.4/README.md) | [sase-1xe.4](sase-1xe.4.md) | 2 |
| [bbugyi200.athena.sase-1xe.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.5/README.md) | [sase-1xe.5](sase-1xe.5.md) | 1 |
| [bbugyi200.athena.sase-1xe.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.6.md) | [sase-1xe.6](sase-1xe.6.md) | 1 |
| [bbugyi200.athena.sase-1xe.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md) | [sase-1xe.7](sase-1xe.7.md) | 1 |
| [bbugyi200.athena.sase-1xe.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.8.md) | [sase-1xe.8](sase-1xe.8.md) | 1 |
| [bbugyi200.athena.sase-1xe.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.9/README.md) | [sase-1xe.9](sase-1xe.9.md) | 1 |
| [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.land/README.md) | [sase-1xe](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@eb22ee7`](https://github.com/sase-org/sase-core/commit/eb22ee7b9692816ac9bb0a7b0b7718606502a649) | feat(note-attachment): decide whether prompt captures may be published | [sase-1xe.1](sase-1xe.1.md) | 2026-12-12 12:20:56 EST |
| sase | [`4420f8a`](https://github.com/sase-org/sase/commit/4420f8a9ff298fc9cb480d777de34367174d02bc) | fix(agents-sync): keep private prompt captures out of public sidecars | [sase-1xe.1](sase-1xe.1.md) | 2026-12-12 12:22:21 EST |
| sase | [`46a9b8e`](https://github.com/sase-org/sase/commit/46a9b8ebdd79e8d9a042fe6c9aa43f3ba9cd9c30) | fix(rust-install): swap the rebuilt extension in atomically | [sase-1xe.2](sase-1xe.2.md) | 2026-12-12 13:34:30 EST |
| sase-core | [`sase-core@10fc781`](https://github.com/sase-org/sase-core/commit/10fc781f86d57199f018c2bd3f2124ccc6e1a0c7) | feat(agent-launch): let callers require settled same-plan waits | [sase-1xe.3](sase-1xe.3.md) | 2026-12-12 15:01:56 EST |
| sase | [`40490f4`](https://github.com/sase-org/sase/commit/40490f4b33abb1177d7e1a7ea5071d988c7962a0) | fix(agent): resolve same-plan waits when the producer settles | [sase-1xe.3](sase-1xe.3.md) | 2026-12-12 15:03:06 EST |
| sase-core | [`sase-core@3172167`](https://github.com/sase-org/sase-core/commit/317216717c6429cd0f66783b4a64e5a9f8c481f5) | feat(finalizer): add a bounded provenance id for config layers | [sase-1xe.4](sase-1xe.4.md) | 2026-12-12 16:13:53 EST |
| sase | [`cfd151b`](https://github.com/sase-org/sase/commit/cfd151bd45887eb14de0c878e8c0168d269fd3de) | fix(finalizers): let long config paths through finalizer planning | [sase-1xe.4](sase-1xe.4.md) | 2026-12-12 16:15:01 EST |
| sase | [`e12a3b1`](https://github.com/sase-org/sase/commit/e12a3b14ea50b527057a8eae2969fed9ea7728eb) | fix(claude): see through wrappers in the helper guard | [sase-1xe.5](sase-1xe.5.md) | 2026-12-12 17:02:43 EST |
| sase | [`f712a4c`](https://github.com/sase-org/sase/commit/f712a4c77533de8482ce9d25de68fe3632971df4) | fix(monitor): settle dead monitors exactly once | [sase-1xe.6](sase-1xe.6.md) | 2026-12-12 18:31:26 EST |
| sase | [`38f74f2`](https://github.com/sase-org/sase/commit/38f74f2e599d37b608bd185f17cff2b8077c7f36) | fix(bead-attachments): find attachment stores from managed workspaces | [sase-1xe.7](sase-1xe.7.md) | 2026-12-12 19:27:44 EST |
| sase | [`335ada5`](https://github.com/sase-org/sase/commit/335ada5f529c2b7efddcf004c823599998184511) | fix(sudo): redact credential values from run receipts | [sase-1xe.8](sase-1xe.8.md) | 2026-12-12 20:22:07 EST |
| sase | [`1471ad4`](https://github.com/sase-org/sase/commit/1471ad454f9e7355969c8edf719e5b7f15163948) | fix(tui): cancel restart when pre-restart draft stash fails | [sase-1xe.9](sase-1xe.9.md) | 2026-12-12 20:37:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m7--code][1] | Check whether this epic owns sase-1xb before closing it | 1 |
| read-by | [agent:sase-1xe.7][2] | parent epic notes | 1 |
| read-by | [agent:toobig-b9.test_axe_chop_escalation.0--1][3] | Check whether this active epic touches tool-run admission timing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m7.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.7/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md

<!-- sase:referenced-by:end -->
