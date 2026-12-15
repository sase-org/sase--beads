# Bead: sase-bg — Task beads — capture, triage, and work discovered follow-ups

[Bead Pages](../README.md) / sase-bg

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bg.land`
**Created:** 2026-07-30 18:55:14 EDT · **Closed:** 2026-07-30 23:12:54 EDT
**Plan:** [202607/task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202607/task_beads.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/task_beads.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/task_beads.md

<!-- sase:links:end -->

## Description

Discovered follow-up work has a first-class destination: phase agents record PROPOSED FOLLOW-UP notes, land agents file them as task beads and mark them ready, a builtin chop raises a per-bead triage gate whose default action launches a detached #bd/work_task agent, and the task type and ready status render beautifully on every bead surface.

## Notes

[2026-07-31T03:12:54Z · sase-bg.land] Verified all 10 phases against source and commits (cf4088f75, d0da0d94f, 6e02e3063, 879af9b08, 2ce43ee3e, f592b43df, 010fe0fc0, d8028eeeb, cfeeabc34 here; 2e3ff72 in sase-core).

VERIFIED: Rust core task/ready wire variants, validation, migrations and redefined ready query (sase-core 2e3ff72); Python mirror in model.py Issue.validate with all six task/ready rules; bead_type_presentation.py as single type authority plus the ready row in BEAD_STATUS_PRESENTATIONS; ACE Tasks section, type-aware status cycle (_next_plans_bead_status), readiness chips, filters, agent bead lane and autocomplete with regenerated PNG goldens; bead page roster/identity glyphs and mobile READY default filter; bd/next removed and bd/work_phase_bead redirected to PROPOSED FOLLOW-UP notes, bd/land_epic teaching task-bead filing, bd/work_task added with its tag and resolver; sase bead work task path, task_launch.py and the task_worker alias; task_gate.py TaskTriage kind wired through _ADAPTERS.apply_side_effects (launch -> detached task with id written to response.json; close -> in-process close with resolution=canceled and the feedback reason) plus ACE and mobile surfaces; sase_chop_bead_task_triage.py with locked state-file dedupe, stale-gate cancellation and generation-safe request ids; memory template regenerated into sase/memory/sase.md, AGENTS.md and all provider shims; docs/beads.md and docs/notifications.md.

LIVE CHECK: created sase-bh and sase-bi as task beads, marked both ready, and sase bead ready listed exactly those two with the new empty-state semantics; sase bead stats now shows Ready and Tasks rows; sase bead work --help documents the task path.

GATES: just check passes fmt, keep-sorted, ruff, mypy, pyscripts, changelog, symvision and toobig; just test passes 24,685 with 7 skipped and 0 failures.

INTEGRATION: only one non-epic commit interleaved with the epic (cb779f7df, an unrelated test-module split); master is level with origin/master. Completed the plan's land-agent deployment step: sase skill init --force plus chezmoi apply published the task-bead sase_beads skill to all five providers (destination manifest was stale at 384eaa437), so init skills --check is now clean.

FOLLOW-UPS: the only PROPOSED FOLLOW-UP note (sase-bg.6, stale sase-bf symvision whitelist entries plus coerce_var_value/decode_var_value) was NOT filed because it is already resolved: the Justfile whitelist holds no sase-bf entries and neither helper exists in the tree. Filed sase-bh (sase-core v0.17.0 is unreleased, so the sase-core-rs>=0.16.0,<0.17.0 pin points at a core without task beads; merging the release PR publishes to PyPI and belongs to the owner) and sase-bi (orphaned commit_vars_finalizer SDD prompt keeps sase validate red).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-bg.1](sase-bg.1.md) | Rust core task type, ready status, and ready-query redefinition | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bg.10](sase-bg.10.md) | Memory template, sase\_beads skill, and documentation | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bg.2](sase-bg.2.md) | Python model mirror, parsers, and CLI text | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bg.3](sase-bg.3.md) | Shared bead type and ready status presentation | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-bg.4](sase-bg.4.md) | ACE TUI task surfaces and PNG goldens | ✓ closed | large | 2026-07-30 | 1 | 1 |
| [sase-bg.5](sase-bg.5.md) | Bead pages, mobile wire, and remaining text surfaces | ✓ closed | small | 2026-07-30 | 1 | 1 |
| [sase-bg.6](sase-bg.6.md) | Remove bd/next, rewire capture, add bd/work\_task | ✓ closed | medium | 2026-07-30 | 1 | 1 |
| [sase-bg.7](sase-bg.7.md) | sase bead work for task beads and detached submitter | ✓ closed | large | 2026-07-30 | 1 | 1 |
| [sase-bg.8](sase-bg.8.md) | TaskTriage gate kind end to end | ✓ closed | large | 2026-07-30 | 1 | 1 |
| [sase-bg.9](sase-bg.9.md) | bead\_task\_triage builtin chop | ✓ closed | medium | 2026-07-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-bg: Task beads — capture, triage, and work discovered follow-ups [closed]"]
    n1["sase-bg.1: Rust core task type, ready status, and ready-query redefinition [closed]"]
    n2["sase-bg.10: Memory template, sase_beads skill, and documentation [closed]"]
    n3["sase-bg.2: Python model mirror, parsers, and CLI text [closed]"]
    n4["sase-bg.3: Shared bead type and ready status presentation [closed]"]
    n5["sase-bg.4: ACE TUI task surfaces and PNG goldens [closed]"]
    n6["sase-bg.5: Bead pages, mobile wire, and remaining text surfaces [closed]"]
    n7["sase-bg.6: Remove bd/next, rewire capture, add bd/work_task [closed]"]
    n8["sase-bg.7: sase bead work for task beads and detached submitter [closed]"]
    n9["sase-bg.8: TaskTriage gate kind end to end [closed]"]
    n10["sase-bg.9: bead_task_triage builtin chop [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n3
    n3 -.-> n4
    n3 -.-> n8
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n2
    n6 -.-> n2
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bg.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.1/README.md) | [sase-bg.1](sase-bg.1.md) | 1 |
| [bbugyi200.athena.sase-bg.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.10/README.md) | [sase-bg.10](sase-bg.10.md) | 1 |
| [bbugyi200.athena.sase-bg.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.2/README.md) | [sase-bg.2](sase-bg.2.md) | 1 |
| [bbugyi200.athena.sase-bg.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.3/README.md) | [sase-bg.3](sase-bg.3.md) | 1 |
| [bbugyi200.athena.sase-bg.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-bg.4.md) | [sase-bg.4](sase-bg.4.md) | 1 |
| [bbugyi200.athena.sase-bg.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.5/README.md) | [sase-bg.5](sase-bg.5.md) | 1 |
| [bbugyi200.athena.sase-bg.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.6/README.md) | [sase-bg.6](sase-bg.6.md) | 1 |
| [bbugyi200.athena.sase-bg.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-bg.7.md) | [sase-bg.7](sase-bg.7.md) | 1 |
| [bbugyi200.athena.sase-bg.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-bg.8.md) | [sase-bg.8](sase-bg.8.md) | 1 |
| [bbugyi200.athena.sase-bg.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.9/README.md) | [sase-bg.9](sase-bg.9.md) | 1 |
| [bbugyi200.athena.sase-bg.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bg.land/README.md) | [sase-bg](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cf4088f`](https://github.com/sase-org/sase/commit/cf4088f751c30827fb016c17d3697bbc02fb6cdc) | feat!: replace bd/next with task bead workflow | [sase-bg.6](sase-bg.6.md) | 2026-07-30 19:11:54 EDT |
| sase-core | [`sase-core@2e3ff72`](https://github.com/sase-org/sase-core/commit/2e3ff7293926aedac27af4fa5f471a7a93fc1884) | feat(bead)!: add task beads and ready workflow | [sase-bg.1](sase-bg.1.md) | 2026-07-30 19:13:22 EDT |
| sase | [`d0da0d9`](https://github.com/sase-org/sase/commit/d0da0d94f9f4a8c748c68c390c9016ef881566b8) | feat(bead)!: mirror task readiness in Python | [sase-bg.2](sase-bg.2.md) | 2026-07-30 19:52:42 EDT |
| sase | [`6e02e30`](https://github.com/sase-org/sase/commit/6e02e3063a8803bf1c8239aa2c7bffb9c7d39e24) | feat(bead): add shared type presentation helpers | [sase-bg.3](sase-bg.3.md) | 2026-07-30 20:19:42 EDT |
| sase | [`879af9b`](https://github.com/sase-org/sase/commit/879af9b0831fa59a0bccaf580d11f6afd26ffb2c) | feat(bead): launch standalone task workers | [sase-bg.7](sase-bg.7.md) | 2026-07-30 20:45:26 EDT |
| sase | [`2ce43ee`](https://github.com/sase-org/sase/commit/2ce43ee3e84c960fafa9326d15d8cd2f26475756) | feat(bead): show task type and ready status on pages and mobile | [sase-bg.5](sase-bg.5.md) | 2026-07-30 20:45:44 EDT |
| sase | [`f592b43`](https://github.com/sase-org/sase/commit/f592b43dfe5d0c6e1e68ab1e71c2124f6d013d2a) | feat(tui): surface task beads in ACE | [sase-bg.4](sase-bg.4.md) | 2026-07-30 21:15:10 EDT |
| sase | [`010fe0f`](https://github.com/sase-org/sase/commit/010fe0fc067fd818302a8967197297ef5d7c1b34) | feat(gates): add TaskTriage decision workflow | [sase-bg.8](sase-bg.8.md) | 2026-07-30 21:41:42 EDT |
| sase | [`d8028ee`](https://github.com/sase-org/sase/commit/d8028eeebf7f240c76a5f0cd034f0629b066d5c0) | feat(axe): triage ready task beads | [sase-bg.9](sase-bg.9.md) | 2026-07-30 22:31:17 EDT |
| sase | [`cfeeabc`](https://github.com/sase-org/sase/commit/cfeeabc341065b96e91413238bfac374d313bfa7) | feat(beads): teach agents to file task follow-ups | [sase-bg.10](sase-bg.10.md) | 2026-07-30 22:51:32 EDT |
| sase | [`889ddca`](https://github.com/sase-org/sase/commit/889ddca89746bf15b2473e6dc0b3dee09c3e3394) | refactor(bead): retire expired sase-bg epic symbols | [sase-bg](README.md) | 2026-07-30 23:22:39 EDT |
| sase--plans | [`sase--plans@99b45f5`](https://github.com/sase-org/sase--plans/commit/99b45f5d6d4e5a199e385c6db315985b8ce35c01) | Mark task\_beads plan as done | [sase-bg](README.md) | 2026-07-30 23:23:39 EDT |
