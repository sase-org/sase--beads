# Bead: sase-1wr — Make the target of a bare %w obvious

[Bead Pages](../README.md) / sase-1wr

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ku](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ku.md) · **Assignee:** `sase-1wr.land`
**Created:** 2026-12-06 21:19:29 EST
**Plan:** [202612/bare\_wait\_target\_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202612/bare_wait_target_visibility.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bare_wait_target_visibility.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bare_wait_target_visibility.md

<!-- sase:links:end -->

## Description

A WAITING agent always shows which agent it waits on: in its row, its Wait lane, an inlay after each bare %w in its prompt, and a WAITING ON jump roster. A bare %w is resolved once, recorded with how it was resolved, and never re-resolved for display.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wr.1](sase-1wr.1.md) | Project wait identity targets and bare-wait provenance | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [sase-1wr.2](sase-1wr.2.md) | Record and pin bare %wait resolution in the runner | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wr.3](sase-1wr.3.md) | Wait-target projection, row label, and Wait lane provenance | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wr.4](sase-1wr.4.md) | Virtual target inlay after bare %w in the raw prompt | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wr.5](sase-1wr.5.md) | WAITING ON jump roster | ◐ in_progress | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wr: Make the target of a bare %w obvious [in_progress]"]
    n1["sase-1wr.1: Project wait identity targets and bare-wait provenance [closed]"]
    n2["sase-1wr.2: Record and pin bare %wait resolution in the runner [closed]"]
    n3["sase-1wr.3: Wait-target projection, row label, and Wait lane provenance [closed]"]
    n4["sase-1wr.4: Virtual target inlay after bare %w in the raw prompt [closed]"]
    n5["sase-1wr.5: WAITING ON jump roster [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wr.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.1/README.md) | [sase-1wr.1](sase-1wr.1.md) | 2 |
| [bbugyi200.athena.sase-1wr.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.2.md) | [sase-1wr.2](sase-1wr.2.md) | 1 |
| [bbugyi200.athena.sase-1wr.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.3.md) | [sase-1wr.3](sase-1wr.3.md) | 1 |
| [bbugyi200.athena.sase-1wr.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.4/README.md) | [sase-1wr.4](sase-1wr.4.md) | 1 |
| [bbugyi200.athena.sase-1wr.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.5.md) | [sase-1wr.5](sase-1wr.5.md) | 1 |
| [bbugyi200.athena.sase-1wr.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.land/README.md) | [sase-1wr](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2192f04`](https://github.com/sase-org/sase/commit/2192f04d28936ad7c3d94ec2c36c793dbfd9ff7b) | feat(wait): record and pin bare %wait resolution in runner | [sase-1wr.2](sase-1wr.2.md) | 2026-12-06 22:07:00 EST |
| sase-core | [`sase-core@e721d9d`](https://github.com/sase-org/sase-core/commit/e721d9d981cda2de9466fa309d05f8f8f2e3ecb9) | feat(agent-scan): add wait identity targets and bare\_wait wire | [sase-1wr.1](sase-1wr.1.md) | 2026-12-06 22:32:16 EST |
| sase | [`c8885f4`](https://github.com/sase-org/sase/commit/c8885f42ebbfb9d36792ab81c4c63d05674153e5) | feat(agent-scan): carry wait identity targets and bare\_wait on Agent | [sase-1wr.1](sase-1wr.1.md) | 2026-12-06 22:33:28 EST |
| sase | [`91865a9`](https://github.com/sase-org/sase/commit/91865a9da979a3fdec090405b485b01d42e5ddb3) | feat(tui): show wait targets and provenance | [sase-1wr.3](sase-1wr.3.md) | 2026-12-07 00:18:39 EST |
| sase | [`2874fe9`](https://github.com/sase-org/sase/commit/2874fe9f345c8b95990d77b373f208b21c903b50) | feat(tui): show bare wait targets in raw prompts | [sase-1wr.4](sase-1wr.4.md) | 2026-12-07 00:54:23 EST |
| sase | [`4653a68`](https://github.com/sase-org/sase/commit/4653a6811fd290cc949172f7e71f6c830cb63af6) | feat(tui): add WAITING ON jump roster | [sase-1wr.5](sase-1wr.5.md) | 2026-12-07 01:34:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wr.1][1] | Need parent epic DECISIONS, phases, notes, and whether earlier work landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.1/README.md

<!-- sase:referenced-by:end -->
