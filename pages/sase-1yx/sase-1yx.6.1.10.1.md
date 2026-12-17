# Bead: sase-1yx.6.1.10.1 — Hand Bob dispatch from launch gates to approved launch

[Bead Pages](../README.md) / [sase-1yx.6.1.10](sase-1yx.6.1.10.md) / sase-1yx.6.1.10.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.md) · **Assignee:** `sase-1yx.6.1.10.1.land`
**Created:** 2026-12-16 21:50:40 EST · **Closed:** 2026-12-17 00:27:41 EST
**Plan:** [202612/bob\_dispatch\_authority.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_dispatch_authority.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_dispatch_authority.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_dispatch_authority.md

<!-- sase:links:end -->

## Description

Give each request one launch authority across cutover, crashes and rollback while harvest keeps running.

## Notes

[2026-12-17T05:02:04Z · sase-1yx.6.1.10.1.land] Landing audit and triage. No prior epic notes or separate reviewer choices. Read all four phase notes and verified Bob deb912b, 32ebd0f and 3186296 plus SASE e515f0cfcc. No child PROPOSED FOLLOW-UP or NO COMMIT notes. Parent phase sase-1yx.6.1.10 note 2 was a planning handoff to this approved child, with those four implementation commits. Parent note 1 independently reproduced at 12/12 and routed through sase_new_task as a DISCOVERED ISSUE on active epic sase-1yx.6.1 (its phase .6 introduced the CLI in 3b07b83a02). No duplicate and no standalone task. Keep the status --json cross-check. No other proposals. Since planning, SASE return/help and service-test changes and the admission docs refresh are compatible. No unrelated Bob drift or Rust pin change. Epic and parent symbol audits clear. Bob check b00c85eedcb4e992bdaed8bd28a9fdda and 161 focused cases passed. Default gate, report counts, busy ticks, refusal and single legacy submission across cutover verified on fixtures. Additional crash and dependency probes require a repair before close.

[2026-12-17T05:03:50Z · sase-1yx.6.1.10.1.land] Remaining epic work reproduced on Bob 3186296 with temporary ledgers and fakes. After a persisted grant loses its reply, closure drops a local intent while the journal still grants, and 24h paused sends a still-granted bead to ready. Launched reservation plus lost acknowledgement can strand intent after rollback. A changed generation stays queued. Harvest omits dependencies, so the real Rust evaluator says approved instead of blocked on the same grant with an active edge. Revert with one released and one reserved row clears the first local grant and later retries conflict even after the second release. Apply also misses pending gate cleanup on a row that left gated. Keep both epic and parent phase open for the recovery tale and its closeout.

[2026-12-17T05:27:41Z · sase-1yx.6.1.10.1.land] Recovered owned journal grants before close and timeout; waiting grants evaluate current project issues including dependency edges; handoff counts pending gates after leave-gated until cancel; two-grant revert defers local grant cleanup until the fenced commit; launched reservation restores lost grant facts. Focused pytest 183 passed. Bob sase tool run check succeeded. SASE sase tool run check with SYMVISION_EXTERNAL_REPO_PATHS at opened sase-bob succeeded. just symvision passed. No leftover epic-symbol entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.10.1.land.md) | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@c6887e6`](https://github.com/bobs-org/sase-bob/commit/c6887e6d4620941004a1533b11e9f81033040d74) | fix(dispatch): recover owned grants and make handoff replayable | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2026-12-17 00:29:09 EST |
| sase--plans | [`sase--plans@17c6026`](https://github.com/sase-org/sase--plans/commit/17c6026a73fa377c78bc9657170a38880a6ce0b0) | docs(plans): mark bob dispatch authority plan done | [sase-1yx.6.1.10.1](sase-1yx.6.1.10.1.md) | 2026-12-17 00:30:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.10.1.2][1] | Need parent epic DECISIONS and phase list | 1 |
| read-by | [agent:sase-1yx.6.1.10.1.4][2] | Need governing epic decisions before implementing this phase | 1 |
| read-by | [agent:sase-1yx.6.1.land][3] | Verify nested planning-only turns, rollout status and parent obligations for enforcement landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.10.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->
