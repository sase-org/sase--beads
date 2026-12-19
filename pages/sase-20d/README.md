# Bead: sase-20d — Unify SASE-to-Bob task claiming across

[Bead Pages](../README.md) / sase-20d

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9p.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.9p.plan.md) · **Assignee:** `sase-20d.land`
**Created:** 2026-12-18 13:51:15 EST · **Closed:** 2026-12-19 14:41:28 EST
**Plan:** [202612/bob\_task\_bead\_claim.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_bead_claim.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-21b][2] | Active epic unifying #bob manual binds onto sase bob claim and origin: dispatch |
| related | [bead:sase-21m][3] | Phase 2 cross-host follow-up epic to v1 writer-host Bob task claiming implemented in sase-20d |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_bead_claim.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-21b/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-21m/README.md

<!-- sase:links:end -->

## Description

Attach active SASE workers to Obsidian Bob tasks through one guarded sase bob claim engine so #bob(...) and /bob_task_bead deliver full origin: dispatch Agent Cards, enforced evidence, and truthful Review on the writer host without double-launching or mutating on refusal.

## Notes

[2026-12-19T19:41:28Z · sase-20d.land] Verified all 6 phases (sase-20d.1..6, zero NO COMMIT notes) and all 5 DECISIONS (upgrade_bob_macro=upgrade, require_dispatch_ok=route_and_privacy, skill_name=bob_claim, allow_scheduled_blocked=date_and_priority, chezmoi_copy_template=skip) across sase (3916f0cf32, 640e39937d) and sase-bob (5a3ee34..5b14f75). Fixed landing verification and post-start integration gaps: (1) added --source {cli,skill} to sase bob claim, passed --source skill in bob_claim.md, and allowed skill/cli claim_source in harvest linker completion so /bob_claim skips non-lead swarm members and completes linker reports; (2) integrated claim.py with post-start sase-20v.1 task note and image mirroring (prepare_task_mirror, preflight recovery, upload_all, zero-mutation image refusals); (3) preserved child-epic tracking in harvest.py if an upgraded plan's original short worker name is reused; (4) added missing Phase 6 always-on integration coverage in tests/test_claim_integration.py plus unit tests and updated docs/commands.md and docs/macro.md; (5) wired resolve_assigned_bead_id() into sase commit_finalizer_prompting.py and tool/executor_recording.py. Verified sase-bob ToolRun 496b53e04801f0cdf93d7a749e1a09c2 (ruff/format/mypy strict pass, 1225 passed, 73 e2e skipped, 7 KNOWN sase-20u, 0 NEW, 90.31% coverage) and sase focused tests (30 passed, ruff/mypy pass). Follow-up triage via /sase_new_task: +1 sase-20u (sase-20d.3/.4/.5/.6 research_swarm_unavailable), +1 sase-219 (sase-20d.4/.5 PyPI sase>=0.18.0 floor), created sase-21k (CI, small: lean-wait sitecustomize from sase-20d.1/.2/.6), created sase-21l (flake, large, related sase-1q0: busy_sibling microbench from sase-20d.1/.6), created sase-21m (feature, large, related sase-20d: Phase 2 cross-host gateway bob/claim RPC & remote host_completion per plan); declined sase-20d.1 stale tale|epic schema (resolved by sase-208), sase-20d.2 89.7% coverage (resolved at 90.31%), and chezmoi_copy_template (skipped per decision). Zero epic-symbols for sase-20d. Post-landing reminder: human-gated install and sase skill init --force for /bob_claim after sase-1yx.9 settles.

[2026-12-19T21:28:05Z · sase-20d.land--1] Monitor 3zrxxgnhxsn5 / ToolRun 9676eb9a19d83429f38285060845c9e0 (just check) finished with all 20 lint/fmt/validation/symvision/committed-plans stages exiting 0 and escalated full test suite 67880 passed, 31 skipped, 3 KNOWN (sase-21k x2, sase-21l x1), 0 NEW (verdict: no_new_failures). Prepared no-new host completion failed closed with no_new_receipt_fingerprint_changed solely because just check's sub-stage _setup upgraded toolchain.sase-core-rs 0.46.12 -> 0.46.13 mid-run (mutated_input=true, zero repo/input diffs); corroborated existing bug sase-201 (+1) via /sase_new_task. Proceeding with direct /sase_final commit declaration for sase, sase-bob, and plans.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-20d.1](sase-20d.1.md) | SASE assigned-bead fallback, atomic turn binding, and work\_research fix | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-20d.2](sase-20d.2.md) | Ledger v7 attached-worker schema and sase\_api adapters | ✓ closed | medium | 2026-12-18 | 1 | 2 |
| [sase-20d.3](sase-20d.3.md) | Guarded sase bob claim engine and CLI | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-20d.4](sase-20d.4.md) | Harvest and reactions support for attached workers | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-20d.5](sase-20d.5.md) | Fallback plugin skill and upgraded | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [sase-20d.6](sase-20d.6.md) | End-to-end and safety verification suite for sase bob claim | ✓ closed | medium | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-20d: Unify SASE-to-Bob task claiming across [closed]"]
    n1["sase-20d.1: SASE assigned-bead fallback, atomic turn binding, and work_research fix [closed]"]
    n2["sase-20d.2: Ledger v7 attached-worker schema and sase_api adapters [closed]"]
    n3["sase-20d.3: Guarded sase bob claim engine and CLI [closed]"]
    n4["sase-20d.4: Harvest and reactions support for attached workers [closed]"]
    n5["sase-20d.5: Fallback plugin skill and upgraded [closed]"]
    n6["sase-20d.6: End-to-end and safety verification suite for sase bob claim [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-20d.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.1/README.md) | [sase-20d.1](sase-20d.1.md) | 1 |
| [bbugyi200.apollo.sase-20d.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.2.md) | [sase-20d.2](sase-20d.2.md) | 2 |
| [bbugyi200.apollo.sase-20d.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.3/README.md) | [sase-20d.3](sase-20d.3.md) | 1 |
| [bbugyi200.apollo.sase-20d.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.4/README.md) | [sase-20d.4](sase-20d.4.md) | 1 |
| [bbugyi200.apollo.sase-20d.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.5/README.md) | [sase-20d.5](sase-20d.5.md) | 1 |
| [bbugyi200.apollo.sase-20d.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.6.md) | [sase-20d.6](sase-20d.6.md) | 1 |
| [bbugyi200.apollo.sase-20d.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.land.md) | [sase-20d](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3916f0c`](https://github.com/sase-org/sase/commit/3916f0cf329303a19a20fe74e076f9754a79864d) | feat(beads): bind assigned bead work to turns | [sase-20d.1](sase-20d.1.md) | 2026-12-18 19:36:48 EST |
| sase | [`640e399`](https://github.com/sase-org/sase/commit/640e39937d3ed4b7ba57b36fb5b23e4833efd2a4) | chore(symvision): verify turn binding against the linked Bob adapters | [sase-20d.2](sase-20d.2.md) | 2026-12-19 08:41:55 EST |
| sase-bob | [`sase-bob@5a3ee34`](https://github.com/bobs-org/sase-bob/commit/5a3ee34d5184afb7f66c46f52763f2d3e86d15fb) | feat(bob-sase): track attached workers and bind their SASE beads | [sase-20d.2](sase-20d.2.md) | 2026-12-19 08:42:56 EST |
| sase-bob | [`sase-bob@686654f`](https://github.com/bobs-org/sase-bob/commit/686654f041606f92f6a4ec6739600a0af2da67d4) | feat(bob-sase): add guarded claim engine and sase bob claim CLI | [sase-20d.3](sase-20d.3.md) | 2026-12-19 09:09:17 EST |
| sase-bob | [`sase-bob@c77a257`](https://github.com/bobs-org/sase-bob/commit/c77a257f490bb3044d22213ad7275722e9c3f08f) | feat(harvest): track attached workers and escalate direct to plan | [sase-20d.4](sase-20d.4.md) | 2026-12-19 09:35:44 EST |
| sase-bob | [`sase-bob@df8de6d`](https://github.com/bobs-org/sase-bob/commit/df8de6d40be6ebbeb2a4bc3a7906ee208f3380fe) | feat(bob): fallback bob\_claim skill and upgraded #bob macro with claim-engine attach | [sase-20d.5](sase-20d.5.md) | 2026-12-19 10:03:56 EST |
| sase-bob | [`sase-bob@5b14f75`](https://github.com/bobs-org/sase-bob/commit/5b14f758c972f3be7370ce3ce88c8b523f72b85f) | test(claim): add end-to-end claim safety coverage | [sase-20d.6](sase-20d.6.md) | 2026-12-19 10:27:50 EST |
| sase | [`98900e4`](https://github.com/sase-org/sase/commit/98900e42d4ade7cb967f1e7264ed822c0143043a) | feat(beads): resolve mid-turn assigned bead in commit prompting and tool recording | [sase-20d](README.md) | 2026-12-19 16:29:59 EST |
| sase-bob | [`sase-bob@7555289`](https://github.com/bobs-org/sase-bob/commit/7555289fd8b0ec0af47c182927e6ce529d53498d) | fix(claim): mirror Bob notes/images, add --source skill, and complete claim verification | [sase-20d](README.md) | 2026-12-19 16:37:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.land][1] | Check coexisting Bob claim and umbrella decisions for interface conflicts and outstanding proposals | 1 |
| read-by | [agent:sase-1yx.land][2] | Check whether sase-20w owns the Note 3 discovered issue from 1ok and whether sase-20d overlaps sase-1yx | 1 |
| read-by | [agent:sase-20d.3][3] | Read parent epic details and notes | 1 |
| read-by | [agent:sase-20d.land--1][4] | Confirm sase-20d closed status and parent_bead before finalizing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1yx.8.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1yx.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-20d.3/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-20d.land.md

<!-- sase:referenced-by:end -->
