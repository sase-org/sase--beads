# Bead: sase-21g — Update Obsidian agent status reliably when plans are approved or answered

[Bead Pages](../README.md) / sase-21g

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1om--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1om.md) · **Assignee:** `sase-21g.land`
**Created:** 2026-12-19 10:11:00 EST · **Closed:** 2026-12-19 17:44:05 EST
**Plan:** [202612/fix\_needs\_review\_after\_plan\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fix_needs_review_after_plan_approval.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md

<!-- sase:links:end -->

## Description

On the first harvest with reliable evidence, retire the answered plan's reason and notification ID. Show current work, a new human decision or a terminal result.

## Notes

[2026-12-19T18:40:01Z · sase-21g.land] Follow-up triage via /sase_new_task for sase-21g.3. Note #1's empty claimed research queue and #2's six other research tests all reproduce on Bob 8f0f5f2 when get_all_macros returns {} and pass with the research provider installed. Recorded +1 on the exact duplicate sase-20u for all seven. Note #1's other failure, test_a_draft_with_attachments_creates_one_note_with_manifest, was already tracked on active sase-20v.1 and fixed by 8f0f5f2. Its fixture now matches the generated and stored text, and I confirmed it passes in both runs. Added evidence to sase-20v.1 and declined a new task because that failure is resolved. No other proposals or NO COMMIT notes.

[2026-12-19T18:40:53Z · sase-21g.land] Landing review suspended for a child repair plan. Read the original plan, all three phases and all six child notes. No prior epic notes, parent, NO COMMIT cases or epic symbols. Verified commits sase-core 98356c9e (.1 did commit after its note), host 8d1bda49e1 and sase-bob e58116d. Host 58138de7af already pins 76866ad8 via a7a1a9926b, which includes 98356c9e and 2ac03224. Reviewed intervening mainline changes since creation including sase-20w grant/proc/liveness and symptom replay, claim tests, attachment mirroring through Bob 8f0f5f2, snippet, init, hood and Symvision changes. No unrelated integration edits needed. 31 host tests and 1210 Bob tests passed (73 skipped, no rerun of real binaries here) including both grant replay workers. Commit-only Declined works on the supported happy path. Queued is violated when gate_answered meets an older live named record. Isolated replays also showed a worker question inheriting a spent launch ID, phase and land questions erased by missing observations, a prior Running note masking first progress and failure, and recycled workers refreshing stale observations. Real host lookup under disposable projects treated a claimed live monitor PID and a dead one alike as waiting without pgid or supervisor identity. Conflicting gate snapshots leaked a spent notification or authorized failure, and malformed selections could prove rejection or commit. Child work needs a Rust commit before the host can advance its pin, plus correction of Bob mapping and source-backed tests. Recheck these and the recorded follow-up results before closing. Do not mark the original plan done yet.

[2026-12-19T22:10:36Z · sase-21g.4.land] Nested landing update for sase-21g.4. Keep this plan open. The previous landing findings were rechecked, but on Bob d22efce I reproduced loss of a phase question when another phase waited during a missing poll, a stale notification surviving a change of child with identical progress, a wait masking a confirmed launch failure, and a kindless same-member question labeled plan approval. See the repair epic notes for the reproduced cases and completed follow-up triage. Bob check 9b66ee30d2f22949c1892defb6913310 passed 1,272 tests with 77 skipped, and 34 host tests passed. The remaining repair tale includes both landings, subject to verifying the corrections and rechecking this plan and descendants.

[2026-12-19T22:44:05Z · sase-21g.4.land--code] Close sase-21g after sase-21g.4 preserve_worker_questions landing. Rechecked parent plan 202612/fix_needs_review_after_plan_approval.md, all three phases closed done (sase-21g.1 host completion classification, sase-21g.2 core pin pending_gate_kind, sase-21g.3 Bob mapping), child epic sase-21g.4 closed with ledger v9 plan_question and per-worker harvest retention. Core pin b8e25f7b includes 2ac03224, 98356c9e, 76866ad8; host bddc624aa0; Bob d65aeda/d22efce plus working tree (test_harvest 206, test_ledger 112, grant/gateway/api/client 125, sase tool run check succeeded). Prior sase-21g.3 follow-ups already corroborated on sase-20u; attachment fixture fixed at 8f0f5f2 recorded on sase-20v.1. Both epic-symbol lists empty, plan links valid. just symvision in SASE fails pre-existing on clean tree (unused ace/tui, unrelated to Bob). Plans 202612/fix_needs_review_after_plan_approval.md status done. No further parent.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21g.1](sase-21g.1.md) | Classify settled gate turns and monitor turns accurately in host completion | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-21g.2](sase-21g.2.md) | Pin the core revision and expose pending\_gate\_kind in SASE host\_completion | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [sase-21g.3](sase-21g.3.md) | Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob | ✓ closed | medium | 2026-12-19 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21g: Update Obsidian agent status reliably when plans are approved or answered [closed]"]
    n1["sase-21g.1: Classify settled gate turns and monitor turns accurately in host completion [closed]"]
    n2["sase-21g.2: Pin the core revision and expose pending_gate_kind in SASE host_completion [closed]"]
    n3["sase-21g.3: Clear Needs you after plan approval across all plan, epic, and direct flows in sase-bob [closed]"]
    n4["sase-21g.4: Preserve current decisions and worker evidence after plan approval [closed]"]
    n5["sase-21g.4.1: Validate gate snapshots and distinguish monitor startup from owner evidence [closed]"]
    n6["sase-21g.4.2: Respect session evidence and preserve current child questions in Bob [closed]"]
    n7["sase-21g.4.3: Advance the host pin and replay the corrected verdicts through the real index [closed]"]
    n8["sase-21g.4.4: Prove the repaired transitions with persisted Bob notes [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n1 -.-> n2
    n2 -.-> n3
    n5 -.-> n7
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md) | [sase-21g.1](sase-21g.1.md) | 1 |
| [bbugyi200.athena.sase-21g.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.2.md) | [sase-21g.2](sase-21g.2.md) | 1 |
| [bbugyi200.athena.sase-21g.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.3.md) | [sase-21g.3](sase-21g.3.md) | 1 |
| [bbugyi200.athena.sase-21g.4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.1/README.md) | [sase-21g.4.1](sase-21g.4.1.md) | 1 |
| [bbugyi200.athena.sase-21g.4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.2/README.md) | [sase-21g.4.2](sase-21g.4.2.md) | 1 |
| [bbugyi200.athena.sase-21g.4.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.4.3.md) | [sase-21g.4.3](sase-21g.4.3.md) | 1 |
| [bbugyi200.athena.sase-21g.4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md) | [sase-21g.4.4](sase-21g.4.4.md) | 1 |
| [bbugyi200.athena.sase-21g.4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.4.land.md) | [sase-21g.4](sase-21g.4.md) | 2 |
| [bbugyi200.athena.sase-21g.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.land.md) | [sase-21g](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@98356c9`](https://github.com/sase-org/sase-core/commit/98356c9e8d25db7555d817db69245603ea81b74a) | feat(agent-scan): classify host completion with pending gate kind | [sase-21g.1](sase-21g.1.md) | 2026-12-19 11:08:10 EST |
| sase | [`8d1bda4`](https://github.com/sase-org/sase/commit/8d1bda49e12a843149e17192c83fe8dd0232f3fd) | feat(host-completion): pin core and expose pending\_gate\_kind | [sase-21g.2](sase-21g.2.md) | 2026-12-19 12:27:45 EST |
| sase-bob | [`sase-bob@e58116d`](https://github.com/bobs-org/sase-bob/commit/e58116db5d075940f874ae26090ef4e0694319a8) | fix(dispatch): clear approval waits after plan handoff | [sase-21g.3](sase-21g.3.md) | 2026-12-19 13:22:55 EST |
| sase-bob | [`sase-bob@d65aeda`](https://github.com/bobs-org/sase-bob/commit/d65aeda5196efb288052f2d4723c67eeb33e3723) | fix(bob-harvest): respect session evidence and preserve child questions | [sase-21g.4.2](sase-21g.4.2.md) | 2026-12-19 14:04:38 EST |
| sase-core | [`sase-core@b8e25f7`](https://github.com/sase-org/sase-core/commit/b8e25f7b707ce27ab7ec6b5fc87241675d289511) | fix(agent-scan): validate host completion evidence | [sase-21g.4.1](sase-21g.4.1.md) | 2026-12-19 14:37:28 EST |
| sase | [`bddc624`](https://github.com/sase-org/sase/commit/bddc624aa059f84626f97589a4a084e40ea05df9) | fix(host-completion): pin repaired core and replay gate verdicts | [sase-21g.4.3](sase-21g.4.3.md) | 2026-12-19 15:41:26 EST |
| sase-bob | [`sase-bob@d22efce`](https://github.com/bobs-org/sase-bob/commit/d22efce038bf0f34d028ee8713460ef009eed5df) | fix(harvest): prove repaired plan transitions in real E2E replay | [sase-21g.4.4](sase-21g.4.4.md) | 2026-12-19 16:58:49 EST |
| sase-bob | [`sase-bob@7072cfc`](https://github.com/bobs-org/sase-bob/commit/7072cfc6acbb49535b182dc98f36db8dbf20feb7) | fix(bob-harvest): preserve worker questions across gaps with v9 retention | [sase-21g.4](sase-21g.4.md) | 2026-12-19 17:46:21 EST |
| sase--plans | [`sase--plans@3e155bf`](https://github.com/sase-org/sase--plans/commit/3e155bf0ae5ce378130f9fe16b20ae9f27785e30) | chore(plans): mark preserve\_worker\_questions landings done | [sase-21g.4](sase-21g.4.md) | 2026-12-19 17:48:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21g.1][1] | epic scope | 1 |
| read-by | [agent:sase-21g.4.2][2] | Need top epic decisions governing harvest phase | 1 |
| read-by | [agent:sase-21g.4.4][3] | Check parent epic DECISIONS and context | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md

<!-- sase:referenced-by:end -->
