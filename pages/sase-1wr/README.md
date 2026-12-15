# Bead: sase-1wr — Make the target of a bare %w obvious

[Bead Pages](../README.md) / sase-1wr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ku](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ku.md) · **Assignee:** `sase-1wr.land`
**Created:** 2026-12-06 21:19:29 EST · **Closed:** 2026-12-07 02:05:03 EST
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

## Notes

[2026-12-07T06:41:35Z · sase-1wr.land] Land review: all five phases verified against plan and code (pin 2192f04d28; wire c8885f42eb + sase-core e721d9d9 pinned in sase-core-revision.txt, no CHANGELOG edit per release-plz; lanes 91865a9da9; inlay 2874fe9f34; roster 4653a6811f incl. reverse_roster=yes WAITED ON BY and the authorized glossary:agent-relation-jump-target edit only). Integration: only unrelated blog commits (8eedb975b7, 085c0827ba) landed since the epic started; nothing to integrate. Follow-up triage: no child recorded a PROPOSED FOLLOW-UP: entry, so no /sase_new_task filings. The plan's Out-of-scope list (composer preview, latest_named candidate rules, sase agent list/mobile labels, w-modal prefill, retry re-resolution) was deliberately not filed: those are planner scoping exclusions, not proposals or discovered defects, and filing them would make a wish list. Remaining epic work, planned as a tale: (1) raw-prompt inlay spans are computed on raw_prompt but inserted into humanized text, so a #gh:<key> ref before %w misplaces the inlay (reproduced: '#gh:widgets %w Can you  → 1kshelp me'); (2) the inlay and detached memo keys use agent_wait_target_views(agent, None), so the name-less 1kt case shows a time-only label instead of the live '1ks'; (3) the identity-target resolver and normalizers are duplicated between _agent_completion_wait_maps.py and agent_wait_targets.py. Epic symbols: none. Parent bead: none.

[2026-12-07T07:05:03Z · sase-1wr.land--1] All five phases verified against plan and code (pin 2192f04d28; wire c8885f42eb with sase-core e721d9d9 pinned in sase-core-revision.txt; lanes 91865a9da9; inlay 2874fe9f34; roster 4653a6811f including the reverse_roster=yes WAITED ON BY roster and the authorized glossary:agent-relation-jump-target strand). No conflicting commits landed since the epic started (only unrelated blog commits 8eedb975b7, 085c0827ba). No child recorded a PROPOSED FOLLOW-UP. This tale fixed the inlay humanized-offset bug, switched inlay labels and detached memo keys to live wait maps, and unified the identity-target resolver (c1205dd801). Focused suites green (raw prompt highlight, wait targets, wait roster, wait section, list wait dependency status, bare wait pin) and sase tool run check ad05130936728993e92ef89ede76a118 green; just symvision clean; epic-symbols empty; plan status done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wr.1](sase-1wr.1.md) | Project wait identity targets and bare-wait provenance | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [sase-1wr.2](sase-1wr.2.md) | Record and pin bare %wait resolution in the runner | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wr.3](sase-1wr.3.md) | Wait-target projection, row label, and Wait lane provenance | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wr.4](sase-1wr.4.md) | Virtual target inlay after bare %w in the raw prompt | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wr.5](sase-1wr.5.md) | WAITING ON jump roster | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wr: Make the target of a bare %w obvious [closed]"]
    n1["sase-1wr.1: Project wait identity targets and bare-wait provenance [closed]"]
    n2["sase-1wr.2: Record and pin bare %wait resolution in the runner [closed]"]
    n3["sase-1wr.3: Wait-target projection, row label, and Wait lane provenance [closed]"]
    n4["sase-1wr.4: Virtual target inlay after bare %w in the raw prompt [closed]"]
    n5["sase-1wr.5: WAITING ON jump roster [closed]"]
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
| [bbugyi200.athena.sase-1wr.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wr.land.md) | [sase-1wr](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2192f04`](https://github.com/sase-org/sase/commit/2192f04d28936ad7c3d94ec2c36c793dbfd9ff7b) | feat(wait): record and pin bare %wait resolution in runner | [sase-1wr.2](sase-1wr.2.md) | 2026-12-06 22:07:00 EST |
| sase-core | [`sase-core@e721d9d`](https://github.com/sase-org/sase-core/commit/e721d9d981cda2de9466fa309d05f8f8f2e3ecb9) | feat(agent-scan): add wait identity targets and bare\_wait wire | [sase-1wr.1](sase-1wr.1.md) | 2026-12-06 22:32:16 EST |
| sase | [`c8885f4`](https://github.com/sase-org/sase/commit/c8885f42ebbfb9d36792ab81c4c63d05674153e5) | feat(agent-scan): carry wait identity targets and bare\_wait on Agent | [sase-1wr.1](sase-1wr.1.md) | 2026-12-06 22:33:28 EST |
| sase | [`91865a9`](https://github.com/sase-org/sase/commit/91865a9da979a3fdec090405b485b01d42e5ddb3) | feat(tui): show wait targets and provenance | [sase-1wr.3](sase-1wr.3.md) | 2026-12-07 00:18:39 EST |
| sase | [`2874fe9`](https://github.com/sase-org/sase/commit/2874fe9f345c8b95990d77b373f208b21c903b50) | feat(tui): show bare wait targets in raw prompts | [sase-1wr.4](sase-1wr.4.md) | 2026-12-07 00:54:23 EST |
| sase | [`4653a68`](https://github.com/sase-org/sase/commit/4653a6811fd290cc949172f7e71f6c830cb63af6) | feat(tui): add WAITING ON jump roster | [sase-1wr.5](sase-1wr.5.md) | 2026-12-07 01:34:29 EST |
| sase | [`c1205dd`](https://github.com/sase-org/sase/commit/c1205dd801bf5d4aece8e5a44b8b6731de120a93) | fix(ace-tui): bare-wait inlay humanized offsets, live labels, shared identity resolver | [sase-1wr](README.md) | 2026-12-07 02:00:17 EST |
| sase--plans | [`sase--plans@ae6bc37`](https://github.com/sase-org/sase--plans/commit/ae6bc37aa5d783235ffa989fa6f90bde3acd02e0) | docs(plans): mark bare\_wait\_target\_visibility done | [sase-1wr](README.md) | 2026-12-07 02:01:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wr.1][1] | Need parent epic DECISIONS, phases, notes, and whether earlier work landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.1/README.md

<!-- sase:referenced-by:end -->
