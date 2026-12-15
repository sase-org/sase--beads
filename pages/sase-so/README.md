# Bead: sase-so — Restore toobig\_split keyed names and chop tribe membership

[Bead Pages](../README.md) / sase-so

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c6.md) · **Assignee:** `sase-so.land`
**Created:** 2026-08-24 07:02:25 EDT · **Closed:** 2026-08-24 10:03:11 EDT
**Plan:** [202608/toobig\_split\_identity\_tribe.md](https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_identity_tribe.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/toobig_split_identity_tribe.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-ss][2] | sase-so.2 routes real chop clan summaries through validate_literal_clan_summary at dispatch, so this guard bites toobig_split chops |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_identity_tribe.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ss/README.md

<!-- sase:links:end -->

## Description

Typed toobig_split admission preserves clan identity and @chop metadata while new agents use concise keyed basename names.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-so.1](sase-so.1.md) | Preserve grouped identity through typed launch planning | ✓ closed | medium | 2026-08-24 | 1 | 2 |
| [sase-so.2](sase-so.2.md) | Promote the first eligible chop member to clan declarer | ✓ closed | medium | 2026-08-24 | 1 | 1 |
| [sase-so.3](sase-so.3.md) | Emit keyed basename templates from bugyi-chops | ✓ closed | small | 2026-08-24 | 0 | 0 |
| [sase-so.4](sase-so.4.md) | Deploy and exercise the repaired chop end to end | ✓ closed | xsmall | 2026-08-24 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-so: Restore toobig_split keyed names and chop tribe membership [closed]"]
    n1["sase-so.1: Preserve grouped identity through typed launch planning [closed]"]
    n2["sase-so.2: Promote the first eligible chop member to clan declarer [closed]"]
    n3["sase-so.3: Emit keyed basename templates from bugyi-chops [closed]"]
    n4["sase-so.4: Deploy and exercise the repaired chop end to end [closed]"]
    n5["sase-so.5: Finish toobig_split release integration and skipped-first live acceptance [in_progress]"]
    n6["sase-so.5.1: Ratchet the published core contract [in_progress]"]
    n7["sase-so.5.2: Perform the skipped-first live drill [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n5 --> n6
    n5 --> n7
    n1 -.-> n2
    n2 -.-> n4
    n3 -.-> n4
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-so.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-so.1/README.md) | [sase-so.1](sase-so.1.md) | 2 |
| [bbugyi200.athena.sase-so.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-so.2/README.md) | [sase-so.2](sase-so.2.md) | 1 |
| [bbugyi200.athena.sase-so.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-so.4/README.md) | [sase-so.4](sase-so.4.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`abefcc4`](https://github.com/sase-org/sase/commit/abefcc4fba5f44198d4375e8ed865b37a81b5c0d) | feat(agent-launch): keep clan and family identity through typed planning | [sase-so.1](sase-so.1.md) | 2026-08-24 07:50:43 EDT |
| sase-core | [`sase-core@8d51bd8`](https://github.com/sase-org/sase-core/commit/8d51bd8df4b9de8c465c4cd8eb54174b17a79800) | feat(agent-launch): preserve grouped identity on typed AgentUnitWire | [sase-so.1](sase-so.1.md) | 2026-08-24 07:52:33 EDT |
| sase | [`4041c17`](https://github.com/sase-org/sase/commit/4041c17e496660326307e422196885ceb795aff7) | feat(axe): promote first eligible chop member to clan declarer at dispatch time | [sase-so.2](sase-so.2.md) | 2026-08-24 08:25:14 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-8q.statistics_pane_helpers.0][1] | Assess whether the active toobig_split release-integration epic owns this independent oversized test file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.statistics_pane_helpers.0/README.md

<!-- sase:referenced-by:end -->
