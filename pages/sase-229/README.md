# Bead: sase-229 — Give Bob task beads their own Bob Task section on every surface

[Bead Pages](../README.md) / sase-229

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.a0.plan.md) · **Assignee:** `sase-229.land`
**Created:** 2026-12-21 15:41:19 EST · **Closed:** 2026-12-22 04:04:14 EST
**Plan:** [202612/bob\_task\_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_section.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md

<!-- sase:links:end -->

## Description

Every surface that shows a bob task bead leads with the Obsidian task as Bryan wrote it, agents receive the same text as inert quoted data, and the bead description holds only worker rules.

## Notes

[2026-12-22T05:58:39Z · sase-229.land] LANDING REVIEW (sase-229.land). Verified all six phases against source: sase-core b654bc7b (contained in sase's core pin 0cc838bc), sase 40e4faf16f, 928d0100e7 and d61dfaa04a, sase-telegram 59ec2dd, sase-bob 8241452. The sase-bob round trip passed 10/10 against source sase and core. Reviewed the unrelated sase commits since 40e4faf16f, including the work_sase_block split ea3c620809: none needs section support or conflicts with it. No NO COMMIT notes and no epic-symbol entries.

REMAINING EPIC WORK, planned as a tale: (1) sase has no committed tests for the show, read, JSON, search, swarm-brief, bead-display and run-protection output from 40e4faf16f (sase-229.4 note #2); (2) 'sase bead read' help and docs still say its output is identical to 'sase bead show', and the inspection and query docs omit section output, task_type_sections and typed-field search.

FOLLOW-UP TRIAGE:
- sase-229.1 #1 (sase-core clippy): created sase-22v. Only the Rust 1.95 toolchain on apollo fails; CI passes.
- sase-229.2 #1 (stale core wheel): declined. 'just install-venv' is the documented remedy for a stale workspace, and the current venv has the bindings.
- sase-229.3 #1 (one-worker full lane): duplicate, +1 on sase-1zh.
- sase-229.3 #2 (Task Type chip reads the registry while rendering): created sase-22x.
- sase-229.4 #1 (stale index.lock flake): same root cause, +1 on sase-1kr.
- sase-229.4 #2 (missing CLI tests): caused by the epic, so it is in the tale.
- sase-229.6 #1 (sase-bob red): created sase-22t (seven stale expectations) and sase-22u (six macro-workflow failures on apollo only); +1 on sase-22k for the route test.
- sase-229.6 #2 (research plugin missing from sase-bob dev setup and CI): duplicate, +1 on sase-20u.
- sase-229.6 #3 (delete the legacy draft branch): created sase-22w, blocked by sase-219.

[2026-12-22T09:04:14Z · sase-229.land--code] LANDED (sase-229.land--code). Finished the two gaps listed in the landing review, note #1, which also records every follow-up outcome.

(1) Tests: added tests/test_bead/test_task_type_section_cli.py for show, read, unquoted sections, JSON, section-less beads, compact search in both the Rust and Python renderers, the swarm brief and the not-installed fallback. Extended test_agent_bead_display.py and test_agent_artifact_run_protection_unconnected.py. Breaking each of 14 behaviors in turn made a test fail.
Those checks exposed one defect, now fixed: the audited read always discarded the fence sase-core computed and recomputed it in Python. Output is unchanged.

(2) Help and docs: 'sase bead read' help, its generated CLI page, and the inspection and query pages now describe fenced sections, issue.task_type_sections and typed-field search.

(3) Verification: ToolRun 9d843ca7986940ec8760cfaea33e8836 passed every lint, docs and validation gate, and 68915 tests. Its 7 failures are not from this change: 6 fail identically on the clean base ea3c620809, and tests/tool/test_admission.py passes alone (KNOWN, sase-1xh). Of the 6, two are sase-21k. The other four are in test_axe_chop_bead_task_triage_admission.py because this workspace built sase-core 60b9df0f, one commit past its pin; sase 4496227350 already fixes them. With this change applied to origin/master dddbe75b40, those four and all section tests pass.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-229.1](sase-229.1.md) | Add section fields, field search and the mobile wire to sase-core | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.2](sase-229.2.md) | Render sections in the bead CLI, agent reads and swarm briefs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.3](sase-229.3.md) | Lead the Agents BEAD lane with the task and fold the rules | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.4](sase-229.4.md) | Show sections in bead detail, modals, pages, gates and mobile | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [sase-229.5](sase-229.5.md) | Parse bead sections safely in the Telegram bead command | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [sase-229.6](sase-229.6.md) | Store the Obsidian task in its own field from sase-bob | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-229: Give Bob task beads their own Bob Task section on every surface [closed]"]
    n1["sase-229.1: Add section fields, field search and the mobile wire to sase-core [closed]"]
    n2["sase-229.2: Render sections in the bead CLI, agent reads and swarm briefs [closed]"]
    n3["sase-229.3: Lead the Agents BEAD lane with the task and fold the rules [closed]"]
    n4["sase-229.4: Show sections in bead detail, modals, pages, gates and mobile [closed]"]
    n5["sase-229.5: Parse bead sections safely in the Telegram bead command [closed]"]
    n6["sase-229.6: Store the Obsidian task in its own field from sase-bob [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-229.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.1/README.md) | [sase-229.1](sase-229.1.md) | 1 |
| [bbugyi200.apollo.sase-229.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.2/README.md) | [sase-229.2](sase-229.2.md) | 1 |
| [bbugyi200.apollo.sase-229.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.3/README.md) | [sase-229.3](sase-229.3.md) | 1 |
| [bbugyi200.apollo.sase-229.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.4/README.md) | [sase-229.4](sase-229.4.md) | 1 |
| [bbugyi200.apollo.sase-229.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.5/README.md) | [sase-229.5](sase-229.5.md) | 0 |
| [bbugyi200.apollo.sase-229.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md) | [sase-229.6](sase-229.6.md) | 1 |
| [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-229.land.md) | [sase-229](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b654bc7`](https://github.com/sase-org/sase-core/commit/b654bc7b936e00e9b204e8586481803a472bbfa6) | feat: add task-type section role, quoted data, search, and mobile wire | [sase-229.1](sase-229.1.md) | 2026-12-21 17:31:08 EST |
| sase | [`40e4faf`](https://github.com/sase-org/sase/commit/40e4faf16f679fba47d5eef7aa7b0e99d735bd5c) | feat(beads): render task-type sections in CLI, reads, swarm and protection | [sase-229.2](sase-229.2.md) | 2026-12-21 18:44:03 EST |
| sase | [`928d010`](https://github.com/sase-org/sase/commit/928d0100e74b4540a2245581dc379f1d03a01a15) | feat(beads): show task-type sections in detail, modals, pages, gates and mobile | [sase-229.4](sase-229.4.md) | 2026-12-21 22:19:21 EST |
| sase | [`d61dfaa`](https://github.com/sase-org/sase/commit/d61dfaa04a02987e22a40e16ab1f600e0e79ffa3) | feat(ace): lead the Agents BEAD lane with task-type sections | [sase-229.3](sase-229.3.md) | 2026-12-21 23:24:50 EST |
| sase-bob | [`sase-bob@8241452`](https://github.com/bobs-org/sase-bob/commit/82414522a83cd3dde803c149efb0446ee3281477) | feat(dispatch): store the Bob task and redo feedback in their own bead fields | [sase-229.6](sase-229.6.md) | 2026-12-22 00:38:53 EST |
| sase | [`af69263`](https://github.com/sase-org/sase/commit/af69263d679bd049e85a97a0b4d16c46b4c5fdaf) | test(beads): cover task-type sections in CLI, search, and swarm output | [sase-229](README.md) | 2026-12-22 04:08:35 EST |
| sase--plans | [`sase--plans@1dc37ff`](https://github.com/sase-org/sase--plans/commit/1dc37ffb5bdf65e17969b3fe56449ce371964a85) | docs(plans): mark the bob\_task\_section epic plan done | [sase-229](README.md) | 2026-12-22 04:09:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-229.3][1] | Epic context and sibling status | 1 |
| read-by | [agent:sase-229.5][2] | need example CHILDREN with PHASES rendering for telegram parser | 1 |
| read-by | [agent:sase-229.6][3] | Epic notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md

<!-- sase:referenced-by:end -->
