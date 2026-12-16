# Bead: sase-1yu — Expected-commit policy — coders must stitch or explain

[Bead Pages](../README.md) / sase-1yu

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.land`
**Created:** 2026-12-15 13:01:30 EST · **Closed:** 2026-12-15 21:22:24 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/expected_commit_policy.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md

<!-- sase:links:end -->

## Description

A commit-expected agent session that ends without a qualifying host-owned stitch settles as a visible, typed outcome (explained or unexplained) instead of a silent green DONE, with a plan-level opt-out for phases and tales that are not meant to commit.

## Notes

[2026-12-16T01:20:13Z · sase-1yu.land] LANDING (sase-1yu.land) — verification: all 9 phases closed and each note addressed; commits 85a468f0ac, 32e1110310, ff2a87393d, 7786fb1788, 8e5c96d5c6, 3ab60d6086, d918356a4c, 752223b858, 7de14e31af on master plus sase-core f224c954 and 97430698 (sase-core-revision.txt pins 97430698). The DECISIONS were honored: flag_lifecycle=scaffold (expected_commit_policy fully removed, flag bead sase-1yv closed); notify_loud, bead_note, and stamp_task_workers=yes all implemented; land_epic_audit sentence present in the bd/land_epic macro. sase bead epic-symbols sase-1yu is empty. No phase left a NO COMMIT note. Integration: of the 6 non-epic commits since start, only 5d35c39032 (gate-turn failed branch) touches the feature; it settles through settle_gate_turn. REMAINING EPIC WORK, planned as a landing tale that also closes this epic: (1) requirement A4's 'rejected gate' dead chain was never wired, so chains ending at a gate with no follow-up stay pending and silent (sase-1yu.3 #2); (2) the advisory is silent for a staged monitor with no --next, which then settles loud unexplained (sase-1yu.6 #1). FOLLOW-UP TRIAGE: sase-1yu.2 #3 -> sase-1yz; sase-1yu.4 #1 -> sase-1z0 (flake); sase-1yu.4 #2 and the sase-1yu.7 observation -> +1 sase-1v2; sase-1yu.4 #3 -> sase-1z1; sase-1yu.5 #2 -> sase-1z2; sase-1yu.5 #3 -> sase-1z3 (it needs a product decision against the plan's at-most-once note rule, so it is not epic work); sase-1yu.5 #4 -> +1 sase-1vx; sase-1yu.6 #3 and the sase-1yu.8 observation -> +1 sase-1vm; sase-1yu.7 #1 -> sase-1z4; sase-1yu.8 #1 -> sase-1z5. sase-1yu.6 #2 (deploy skills) declined, no task: sase init skills --check reports 168 provider skill targets stale globally (last chezmoi deploy 2026-11-30), so a deploy would commit and push the shared dotfiles repo and chezmoi-apply weeks of other landed skill changes. That is the owner's normal sase init flow, not this landing; the epic's sase_var, sase_final, and sase_plan guidance goes live at the next sase init skills.

[2026-12-16T02:22:24Z · sase-1yu.land] Landed. Verified all 9 phases (sase-1yu.1-.9) against their notes and the plan: core projection/reason parser/binding in sase-core f224c954 and expect_commit wire 97430698 (pinned by sase-core-revision.txt); launch stamp, settlement, chip, receipt/notification/bead note/CLI surfaces, final-context advisory, plan opt-out, acceptance tests; flag expected_commit_policy retired (flag bead sase-1yv closed, no Off branches left). Integration: gate failed-branch commit 5d35c39032 settles through settle_gate_turn and is covered by the new gate settlement hook; no other post-start commit touched the feature. Landing tale finished A4: chains ending at a gate with no follow-up now settle unexplained, and the advisory warns a clean agent that stages a monitor with no --next. The tale also normalized the dashed role_suffix metadata (--mon, --gate) so dead-chain causes read '--mon stopped' rather than '----mon stopped'. Verified by sase tool run check 1efe3cf9dec5325f678cf76d01709a21 (all lint stages + scoped tests green). Follow-up triage is recorded in the epic's landing note.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1yu.1](sase-1yu.1.md) | sase-core commit-expectation projection, reason validator, and binding | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [sase-1yu.2](sase-1yu.2.md) | Beta flag plus host-stamped commit\_expectation launch fact and inheritance | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [sase-1yu.3](sase-1yu.3.md) | Settle commit expectation in both completion paths | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [sase-1yu.4](sase-1yu.4.md) | Agents-row commit-expectation chip and detail line | ✓ closed | small | 2026-12-15 | 1 | 1 |
| [sase-1yu.5](sase-1yu.5.md) | Notification, bead note, receipt line, and CLI status text | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [sase-1yu.6](sase-1yu.6.md) | Live sase final context advisory, reserved var, and skill guidance | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [sase-1yu.7](sase-1yu.7.md) | sase-core expect\_commit field on phases and tales | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [sase-1yu.8](sase-1yu.8.md) | Plan opt-out reaches the launch stamp, plus planner guidance | ✓ closed | small | 2026-12-15 | 1 | 1 |
| [sase-1yu.9](sase-1yu.9.md) | End-to-end acceptance sweep and flag lifecycle | ✓ closed | small | 2026-12-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1yu: Expected-commit policy — coders must stitch or explain [closed]"]
    n1["sase-1yu.1: sase-core commit-expectation projection, reason validator, and binding [closed]"]
    n2["sase-1yu.2: Beta flag plus host-stamped commit_expectation launch fact and inheritance [closed]"]
    n3["sase-1yu.3: Settle commit expectation in both completion paths [closed]"]
    n4["sase-1yu.4: Agents-row commit-expectation chip and detail line [closed]"]
    n5["sase-1yu.5: Notification, bead note, receipt line, and CLI status text [closed]"]
    n6["sase-1yu.6: Live sase final context advisory, reserved var, and skill guidance [closed]"]
    n7["sase-1yu.7: sase-core expect_commit field on phases and tales [closed]"]
    n8["sase-1yu.8: Plan opt-out reaches the launch stamp, plus planner guidance [closed]"]
    n9["sase-1yu.9: End-to-end acceptance sweep and flag lifecycle [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n1 -.-> n3
    n1 -.-> n7
    n2 -.-> n3
    n2 -.-> n8
    n3 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n9
    n5 -.-> n9
    n6 -.-> n9
    n7 -.-> n8
    n8 -.-> n9
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.1/README.md) | [sase-1yu.1](sase-1yu.1.md) | 2 |
| [bbugyi200.athena.sase-1yu.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.2/README.md) | [sase-1yu.2](sase-1yu.2.md) | 1 |
| [bbugyi200.athena.sase-1yu.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md) | [sase-1yu.3](sase-1yu.3.md) | 1 |
| [bbugyi200.athena.sase-1yu.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.4/README.md) | [sase-1yu.4](sase-1yu.4.md) | 1 |
| [bbugyi200.athena.sase-1yu.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.5/README.md) | [sase-1yu.5](sase-1yu.5.md) | 1 |
| [bbugyi200.athena.sase-1yu.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.6/README.md) | [sase-1yu.6](sase-1yu.6.md) | 1 |
| [bbugyi200.athena.sase-1yu.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.7/README.md) | [sase-1yu.7](sase-1yu.7.md) | 2 |
| [bbugyi200.athena.sase-1yu.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.8/README.md) | [sase-1yu.8](sase-1yu.8.md) | 1 |
| [bbugyi200.athena.sase-1yu.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md) | [sase-1yu.9](sase-1yu.9.md) | 1 |
| [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yu.land.md) | [sase-1yu](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`85a468f`](https://github.com/sase-org/sase/commit/85a468f0ac4b37feefa9fb4b23f89d410a9dd594) | feat(axe): stamp commit\_expectation launch fact behind expected\_commit\_policy flag | [sase-1yu.2](sase-1yu.2.md) | 2026-12-15 13:50:21 EST |
| sase-core | [`sase-core@f224c95`](https://github.com/sase-org/sase-core/commit/f224c954bda8647bddec508586e5665a97abc395) | feat(finalizer): add commit-expectation projection and bindings | [sase-1yu.1](sase-1yu.1.md) | 2026-12-15 14:38:44 EST |
| sase | [`32e1110`](https://github.com/sase-org/sase/commit/32e1110310171993f869ca9c529f8ccd2956f067) | feat(finalizers): add commit-expectation core adapter | [sase-1yu.1](sase-1yu.1.md) | 2026-12-15 14:40:26 EST |
| sase | [`ff2a873`](https://github.com/sase-org/sase/commit/ff2a87393df6881e5a4ab694621387e0aba429dc) | feat(finalizers): settle commit expectation in both completion paths | [sase-1yu.3](sase-1yu.3.md) | 2026-12-15 15:45:19 EST |
| sase-core | [`sase-core@9743069`](https://github.com/sase-org/sase-core/commit/97430698cdd4f7f95ba34483a3297ccd1b865c93) | feat(plan): add expect\_commit opt-out to phases, tales, bead wire, and work plans | [sase-1yu.7](sase-1yu.7.md) | 2026-12-15 16:14:04 EST |
| sase | [`7786fb1`](https://github.com/sase-org/sase/commit/7786fb17880ab305d792caac5a48a972601d1407) | feat(plan): round-trip the expect\_commit opt-out on plans, phase beads, and work plans | [sase-1yu.7](sase-1yu.7.md) | 2026-12-15 16:16:41 EST |
| sase | [`8e5c96d`](https://github.com/sase-org/sase/commit/8e5c96d5c61865b1eddb3603c11cb4ab8e531781) | feat(finalizers): publish the commit\_expectation advisory in sase final context | [sase-1yu.6](sase-1yu.6.md) | 2026-12-15 16:29:37 EST |
| sase | [`3ab60d6`](https://github.com/sase-org/sase/commit/3ab60d60864c7da227134fe911a7e2d1191817b7) | feat(ace): render commit-expectation chip and detail line on Agents rows | [sase-1yu.4](sase-1yu.4.md) | 2026-12-15 17:08:32 EST |
| sase | [`d918356`](https://github.com/sase-org/sase/commit/d918356a4c4605ea5318a3113c47faeac64d97bd) | feat(plan): carry the expect\_commit opt-out from approved plans to the launch stamp | [sase-1yu.8](sase-1yu.8.md) | 2026-12-15 17:59:12 EST |
| sase | [`752223b`](https://github.com/sase-org/sase/commit/752223b858b505cebd93f3d171fd2536a86e51d8) | feat(finalizers): surface settled commit expectations on every surface | [sase-1yu.5](sase-1yu.5.md) | 2026-12-15 18:09:45 EST |
| sase | [`7de14e3`](https://github.com/sase-org/sase/commit/7de14e31af663832ae754a76ed77bc0dfe099084) | feat(finalizers): retire expected\_commit\_policy flag and add cross-phase acceptance tests | [sase-1yu.9](sase-1yu.9.md) | 2026-12-15 20:04:58 EST |
| sase | [`38fca46`](https://github.com/sase-org/sase/commit/38fca4606faddd3507f6690690c8854e2bf5e1ef) | feat(commit-expectation): settle chains that end at a gate and warn on dead-end monitors | [sase-1yu](README.md) | 2026-12-15 21:26:27 EST |
| sase--plans | [`sase--plans@1ba03c6`](https://github.com/sase-org/sase--plans/commit/1ba03c6f594f5803983f79c23426588572ce09a6) | chore(plans): mark expected\_commit\_policy epic plan done | [sase-1yu](README.md) | 2026-12-15 21:29:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.60.gem][1] | Check expected-commit policy interaction with xlarge and cross-repo epic phases | 1 |
| read-by | [agent:research.60.grk][2] | Need expected-commit epic status as a recent TUI chip precedent | 1 |
| read-by | [agent:sase-1yu.1][3] | Need phase bead IDs for epic-symbol keys | 1 |
| read-by | [agent:sase-1yu.6][4] | Check sibling phase progress and epic notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.60.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.60.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.6/README.md

<!-- sase:referenced-by:end -->
