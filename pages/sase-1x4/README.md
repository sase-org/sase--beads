# Bead: sase-1x4 — Escalation floors for questions, plan proposals, and stranded work

[Bead Pages](../README.md) / sase-1x4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6f.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6f.plan.md) · **Assignee:** `sase-1x4.land`
**Created:** 2026-12-11 20:38:04 EST · **Closed:** 2026-12-12 10:08:34 EST
**Plan:** [202612/escalation\_floors.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/escalation_floors.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors.md

<!-- sase:links:end -->

## Description

A below-floor agent never reaches Bryan first. A question, plan proposal, or judgment strand (`kept`/`unclosed`) from an agent below its configured size floor goes to one bounded, durable, same-session successor at the floor. Bryan sees that boundary only from an at-floor agent, from the successor itself, or with a stated reason when no floor target exists. Every escalation records its outcome so the policy can be re-judged on data.

## Notes

[2026-12-12T08:46:37Z · sase-1x4.land] LAND FOLLOW-UP TRIAGE (sase-1x4.land): (1) sase-1x4.1 #1 (land sase-core, move pin, close sase-1x3): core 605d28a9+fae916ff are on sase-core origin/master and sase pins fae916ff (3d128d1af4); the lander verified the hijack fix (Python adapter passes top_models; opus@max/Fable now Switch) and closed sase-1x3. (2) sase-1x4.1 #2 and sase-1x4.5 #1 (write decisions:escalation-floors): done in 36ef1ab160; its missing metadata status/decided block is folded into the remaining-work plan. (3) sase-1x4.6 #1 (countdown GC flake): existing exact-node bead sase-1vx; triage note added, no +1 (no independent reproduction). (4) sase-1x4.10 #1 (ACE warmup GC test): existing exact-node bead sase-1v2; lander's isolated rerun at 36ef1ab160 passed, triage note added, no +1. (5) Lander review finding not caused by the epic: the Claude helper guard misses root-only sase commands behind wrapper prefixes (timeout/env/nice/bash -c), reproduced, filed as new bug sase-1x5 (medium, ready). Integration: no non-epic commits landed on sase or sase-core since the epic started (plan base 2cd570c338..HEAD is all epic commits), so drift is only between the epic's own phases.

[2026-12-12T08:50:40Z · sase-1x4.land] LAND VERIFICATION (sase-1x4.land): all 10 phases are closed and their commits are on master (sase 3d128d1af4..36ef1ab160; sase-core 605d28a9, fae916ff pinned). Reviewer decisions honored: epic_plan floor @large, floor_alias_fallback, pinned exemption on, decisions:escalation-floors written, no glossary strand. No epic-symbol entries. But code review against the plan found epic-caused defects, so the epic is NOT closed yet: (a) the chop republishes failed/stopped question and plan boundaries only as inbox notifications (no answerable gate), and the fallback and Ask now never mark publication, so boundaries are duplicated; (b) reserved question/plan incidents are never reconciled (TUI Stop on a reserved incident and user kills lose the boundary), lost successors (dead, no done.json) are never reconciled, and crashes further down a successor chain are never seen; (c) strand successors are launched with SASE_AGENT_PLANNED_NAME, which the spawn env scrub removes, so every chop and manual-Escalate strand escalation is marked 'successor disappeared' ~120 s after launch; (d) outcome recording: a non-lineage session member can resolve an incident, plan forwards are recorded before %auto and before the handoff write, reserved replays reset pipe_depth, detached delivery skips lineage, the asker digest does not match the applied decision, voluntary -p fallback is routed to the questions path; (e) surfaces: the chip is missing on the compact load path, the ledger is read under a lock on every Agents load, voluntary incidents have no TUI routes, --esc is missing from the sase-core and TUI suffix sets, and the helper template omits sase_escalate. The remaining work was proposed as a child epic (parent_bead sase-1x4) from plan sase_plan_escalation_floors_landing_fixes.md; this epic's close, symvision, and plan status update wait for that child to land.

[2026-12-12T15:08:34Z · sase-1x4.11.land] Rechecked before closing. Every child is closed, including child epic sase-1x4.11.
LANDING DEFECTS (note 2): (a) the adoption fallback, Ask now, and the chop all publish through publish_withheld_boundary, which creates one answerable gate per incident and finds it again after a crash; (b) reserved incidents are settled by _escalation_chop_reserved, lost and chained successors by the chain-head facts in _escalation_chop_successor, and TUI Stop cancels a reserved incident; (c) strand successors use the deterministic %id(escalation-<incident>) and now launch in the bead's project; (d) only lineage-bearing agents resolve an incident, forwards follow the durable handoff and skip %auto, replays keep pipe_depth, detached delivery writes lineage, the asker digest is the applied one, and voluntary fallbacks route by payload; (e) the chip reads lineage from the compact scan wire, the Agents loader reads the ledger lock-free, voluntary incidents have TUI routes, --esc is in both suffix sets, and the helper template lists sase_escalate.
PLAN RECHECK: floors, ladder, top_models, pinned exemption and the disabled-by-default strand chop match the reviewer decisions; the chop is registered; wait_checks holds stranded alerts for live incidents; the CLI, skill, helper guard, modal action, outcomes report and decisions:escalation-floors are in place.
COMMITS AFTER be551d1898: 03c1357964, 300eabf72e and 7ea3c61c27 only split modules; this work was ported onto them and sase tool run check passes there (run 26408998daa96c3026ee184f0aa1350b). No epic-symbol entries.
REMAINING, tracked separately: sase-1x6 (decision metadata), sase-1x5 (helper guard wrappers), and the failed-gate-creation bug noted on sase-1x4.11.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1x4.1](sase-1x4.1.md) | Shared capability-rung policy in sase-core (fixes sase-1x3) | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.10](sase-1x4.10.md) | Escalation outcomes report | ✓ closed | small | 2026-12-11 | 1 | 1 |
| [sase-1x4.2](sase-1x4.2.md) | Escalation incident transitions and strand eligibility in sase-core | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.3](sase-1x4.3.md) | Python facade, escalation config section, and floor facts | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.4](sase-1x4.4.md) | Stage-time escalation for sase questions | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.5](sase-1x4.5.md) | Stage-time escalation for sase plan propose | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.6](sase-1x4.6.md) | Escalation chop for incident reconciliation and stranded recovery | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.7](sase-1x4.7.md) | Agents tab escalation chip and withheld-boundary routes | ✓ closed | medium | 2026-12-11 | 1 | 1 |
| [sase-1x4.8](sase-1x4.8.md) | Manual Escalate action in the stranded-resolve modal | ✓ closed | small | 2026-12-11 | 1 | 1 |
| [sase-1x4.9](sase-1x4.9.md) | sase agent escalate CLI and /sase\_escalate skill | ✓ closed | medium | 2026-12-11 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1x4: Escalation floors for questions, plan proposals, and stranded work [closed]"]
    n1["sase-1x4.1: Shared capability-rung policy in sase-core (fixes sase-1x3) [closed]"]
    n2["sase-1x4.10: Escalation outcomes report [closed]"]
    n3["sase-1x4.11: Finish escalation floors - exactly-once boundaries, truthful outcomes, and working strand recovery [closed]"]
    n4["sase-1x4.11.1: Shared exactly-once withheld-boundary publisher [closed]"]
    n5["sase-1x4.11.2: Truthful incident outcomes and complete adoption delivery [closed]"]
    n6["sase-1x4.11.3: Chop reconciliation of reserved, lost, and chained question and plan incidents [closed]"]
    n7["sase-1x4.11.4: Working strand escalation identity, failure handling, and re-strand semantics [closed]"]
    n8["sase-1x4.11.5: Agents tab chip and ledger reads, voluntary routes, esc suffix, and records [closed]"]
    n9["sase-1x4.2: Escalation incident transitions and strand eligibility in sase-core [closed]"]
    n10["sase-1x4.3: Python facade, escalation config section, and floor facts [closed]"]
    n11["sase-1x4.4: Stage-time escalation for sase questions [closed]"]
    n12["sase-1x4.5: Stage-time escalation for sase plan propose [closed]"]
    n13["sase-1x4.6: Escalation chop for incident reconciliation and stranded recovery [closed]"]
    n14["sase-1x4.7: Agents tab escalation chip and withheld-boundary routes [closed]"]
    n15["sase-1x4.8: Manual Escalate action in the stranded-resolve modal [closed]"]
    n16["sase-1x4.9: sase agent escalate CLI and /sase_escalate skill [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n3 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n1 -.-> n9
    n1 -.-> n10
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n11
    n10 -.-> n11
    n11 -.-> n12
    n11 -.-> n13
    n12 -.-> n2
    n12 -.-> n14
    n12 -.-> n16
    n13 -.-> n2
    n13 -.-> n15
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.1/README.md) | [sase-1x4.1](sase-1x4.1.md) | 1 |
| [bbugyi200.athena.sase-1x4.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.10/README.md) | [sase-1x4.10](sase-1x4.10.md) | 1 |
| [bbugyi200.athena.sase-1x4.11.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.11.1.md) | [sase-1x4.11.1](sase-1x4.11.1.md) | 1 |
| [bbugyi200.athena.sase-1x4.11.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.2/README.md) | [sase-1x4.11.2](sase-1x4.11.2.md) | 1 |
| [bbugyi200.athena.sase-1x4.11.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.3/README.md) | [sase-1x4.11.3](sase-1x4.11.3.md) | 1 |
| [bbugyi200.athena.sase-1x4.11.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.4/README.md) | [sase-1x4.11.4](sase-1x4.11.4.md) | 2 |
| [bbugyi200.athena.sase-1x4.11.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.5/README.md) | [sase-1x4.11.5](sase-1x4.11.5.md) | 2 |
| [bbugyi200.athena.sase-1x4.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.11.land.md) | [sase-1x4.11](sase-1x4.11.md) | 2 |
| [bbugyi200.athena.sase-1x4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.2/README.md) | [sase-1x4.2](sase-1x4.2.md) | 1 |
| [bbugyi200.athena.sase-1x4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.3/README.md) | [sase-1x4.3](sase-1x4.3.md) | 1 |
| [bbugyi200.athena.sase-1x4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.4/README.md) | [sase-1x4.4](sase-1x4.4.md) | 1 |
| [bbugyi200.athena.sase-1x4.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.5/README.md) | [sase-1x4.5](sase-1x4.5.md) | 1 |
| [bbugyi200.athena.sase-1x4.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.6/README.md) | [sase-1x4.6](sase-1x4.6.md) | 1 |
| [bbugyi200.athena.sase-1x4.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md) | [sase-1x4.7](sase-1x4.7.md) | 1 |
| [bbugyi200.athena.sase-1x4.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md) | [sase-1x4.8](sase-1x4.8.md) | 1 |
| [bbugyi200.athena.sase-1x4.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.9/README.md) | [sase-1x4.9](sase-1x4.9.md) | 1 |
| [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.land.md) | [sase-1x4](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@605d28a`](https://github.com/sase-org/sase-core/commit/605d28a9e582991170a150e10737fc9f51ff7d3e) | feat(capability-rung): shared rung policy with typed floor decisions (fixes sase-1x3) | [sase-1x4.1](sase-1x4.1.md) | 2026-12-11 21:21:28 EST |
| sase-core | [`sase-core@fae916f`](https://github.com/sase-org/sase-core/commit/fae916ff7420c4fbfbdf548e1e8e42b96e8bfdc7) | feat(escalation-incident): add incident transitions and strand eligibility | [sase-1x4.2](sase-1x4.2.md) | 2026-12-11 22:03:30 EST |
| sase | [`3d128d1`](https://github.com/sase-org/sase/commit/3d128d1af4f661bcaab7fb41bf960864d1d12299) | feat(escalation): add Python floor facts and config | [sase-1x4.3](sase-1x4.3.md) | 2026-12-11 23:15:09 EST |
| sase | [`adbab2f`](https://github.com/sase-org/sase/commit/adbab2f65f090394a5281b0572f86e32cf792fd8) | feat(escalation): convert below-floor questions into pipe handoffs | [sase-1x4.4](sase-1x4.4.md) | 2026-12-12 00:05:07 EST |
| sase | [`72f29d1`](https://github.com/sase-org/sase/commit/72f29d12bd16eb35b87c759a0f82aa9cf3f9c849) | feat(plan): stage-time plan escalation to pipe successor below floor | [sase-1x4.5](sase-1x4.5.md) | 2026-12-12 00:53:25 EST |
| sase | [`0bb2abe`](https://github.com/sase-org/sase/commit/0bb2abeb3903f29a20828f363a8ccd99d8d44d8a) | feat(tui): surface escalation chip and withheld-boundary routes | [sase-1x4.7](sase-1x4.7.md) | 2026-12-12 01:40:03 EST |
| sase | [`40c461f`](https://github.com/sase-org/sase/commit/40c461f40d3f87285666b407029f953c1d1bb538) | feat(escalation): add bounded stranded recovery chop | [sase-1x4.6](sase-1x4.6.md) | 2026-12-12 02:11:36 EST |
| sase | [`7856fcc`](https://github.com/sase-org/sase/commit/7856fcc6b37c3ec06f67c5346d96294b9e1feaff) | feat(tui): add Escalate to the stranded-resolve modal | [sase-1x4.8](sase-1x4.8.md) | 2026-12-12 02:39:19 EST |
| sase | [`1dba70b`](https://github.com/sase-org/sase/commit/1dba70bc8c74db616b70200fd1fc0907319e6bae) | feat(agents): implement voluntary escalation via sase agent escalate | [sase-1x4.9](sase-1x4.9.md) | 2026-12-12 02:43:58 EST |
| sase | [`36ef1ab`](https://github.com/sase-org/sase/commit/36ef1ab1605e62ce32d39169151b699d990642a1) | feat(agent): report escalation incident outcomes | [sase-1x4.10](sase-1x4.10.md) | 2026-12-12 03:25:27 EST |
| sase | [`41d4103`](https://github.com/sase-org/sase/commit/41d410384f6754a8dd41a3f7c8bfdb89346d640c) | feat(agent): republish withheld escalation boundaries exactly once | [sase-1x4.11.1](sase-1x4.11.1.md) | 2026-12-12 04:36:13 EST |
| sase | [`1daf140`](https://github.com/sase-org/sase/commit/1daf1401fac5c54b71d61c8ea521fa8553432f75) | feat(escalation): reconcile reserved, lost, and chained incidents in chop | [sase-1x4.11.3](sase-1x4.11.3.md) | 2026-12-12 04:57:52 EST |
| sase | [`c0c931a`](https://github.com/sase-org/sase/commit/c0c931ae3f21414992f1fb8e5ee7356c6e35cf67) | fix(escalation): persist truthful incident outcomes | [sase-1x4.11.2](sase-1x4.11.2.md) | 2026-12-12 05:42:26 EST |
| sase-core | [`sase-core@320e117`](https://github.com/sase-org/sase-core/commit/320e1171f7c30fb6134324d3abb1a5b98ad5fe60) | feat(escalation-incident): preserve application payload fields | [sase-1x4.11.4](sase-1x4.11.4.md) | 2026-12-12 06:14:31 EST |
| sase | [`bb33511`](https://github.com/sase-org/sase/commit/bb335110818623fc6f92cbaa5462c29d77c711b6) | feat(escalation): harden strand recovery identity and reconciliation | [sase-1x4.11.4](sase-1x4.11.4.md) | 2026-12-12 06:44:05 EST |
| sase-core | [`sase-core@89d4494`](https://github.com/sase-org/sase-core/commit/89d449472ab2c1353aa7a8bf1af3cf69ad8c691e) | feat(agent-scan): project escalation\_lineage and recognize --esc | [sase-1x4.11.5](sase-1x4.11.5.md) | 2026-12-12 08:08:49 EST |
| sase | [`be551d1`](https://github.com/sase-org/sase/commit/be551d1898505142499c874298044f0f9f0dbe21) | feat(agents): show escalation chip, lock-free ledger reads, and --esc | [sase-1x4.11.5](sase-1x4.11.5.md) | 2026-12-12 08:10:05 EST |
| sase | [`2b60c18`](https://github.com/sase-org/sase/commit/2b60c188f3e131114174d948def1250a90d2b9b0) | fix(escalation): finish the escalation-floors landing | [sase-1x4.11](sase-1x4.11.md) | 2026-12-12 10:13:24 EST |
| sase--plans | [`sase--plans@441c79a`](https://github.com/sase-org/sase--plans/commit/441c79a3a707d537db4363bac45305a17e7d0631) | docs(plans): mark the escalation-floors epics done | [sase-1x4.11](sase-1x4.11.md) | 2026-12-12 10:15:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.final][1] | Checking escalation epic landing status before sequencing the helper-guard fix | 1 |
| read-by | [agent:sase-1x4.4][2] | Need parent epic DECISIONS, notes, and overall design | 1 |
| read-by | [agent:sase-1x4.5][3] | parent epic context for phase 1x4.5 | 1 |
| read-by | [agent:sase-1x4.7][4] | Need parent epic scope and sibling phases | 1 |
| read-by | [agent:sase-1x4.8][5] | Need parent epic scope, phases, and whether earlier phases landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.7/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.8/README.md

<!-- sase:referenced-by:end -->
