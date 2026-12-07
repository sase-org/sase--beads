# Bead: sase-1wq — Managed workspaces survive a lost origin without stranding or destroying work

[Bead Pages](../README.md) / sase-1wq

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ko](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ko.md) · **Assignee:** `sase-1wq.land`
**Created:** 2026-12-06 15:09:49 EST · **Closed:** 2026-12-06 20:35:09 EST
**Plan:** [202612/managed\_workspace\_origin\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/managed_workspace_origin_loss.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:420fcdba7996185fe33a2341 | attached via sase artifact create --bead |
| related | file:explicit:faa57b2aa47b15390dc014a6 | attached via sase artifact create --bead |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md

<!-- sase:links:end -->

## Description

A managed checkout whose origin was removed self-heals on next use, one bad slot never blocks claims or leases, a run can never finish with unpushed commits it cannot see, and no SASE path deletes or resets away local-only commits without a durable copy.

## Notes

[2026-12-06T23:51:28Z · sase-1wq.land] FOLLOW-UP TRIAGE COMPLETE: Reviewed every child note. The sole PROPOSED FOLLOW-UP is sase-1wq.2 note #1, the loaded-lane crash of tests/service/test_service_host_registry.py::test_run_host_registers_for_its_lifetime_and_removes_on_exit with an isolated pass. Used sase_new_task; searched existing flake tasks and the last-week catalog and inspected active epics. It duplicates READY task sase-1vm. Recorded the proposing phase and its reported recurrence in a supplementary note on sase-1vm. No duplicate task and no independent +1: the check already named that candidate owner and this lander has not independently reproduced the flake. No proposal was discarded. Source history attributes the test to 436e18d9c4 (tailnet-1e.6.1.1), outside this epic; service-supervision epic sase-16g has topical overlap without evidence of causation. Preservation/baseline defects found during this review remain epic work and will be finished by the landing-repair tale.

[2026-12-06T23:52:32Z · sase-1wq.land] LANDING AUDIT: Read every phase note, the approved plan, governing Rust/host-completion decisions, and commits 54b6b0b643, 8c836e29fd, 916f8cd1a3, 1b704fa41f plus sase-core 0a0f9341. Rust restore and pin match; memory_init_in_agent=defer is implemented. Reviewed non-epic commits ff35c784ee, 6f34cbc354, 08c03e8d80 (blog/docs only); freshly fetched origin/master still equals 1b704fa41f, with no integration changes needed there. Existing targeted regression selection: 159 passed. No epic-symbol entries; no parent_bead. EPIC REMAINS INCOMPLETE: disposable real-Git reproductions prove required preservation returns None for a tag-only local commit and for malformed packed-refs; lease prep can reset a non-current main branch while preserving only detached HEAD, leaving zero bundles; remote-identified sidecar materialization with origin removed deletes a clean local-only commit without preservation; a normally materialized managed linked clone lacks checkout.json and the finalizer baseline guard treats it as unmanaged. Direct linked-reclone review also proves the phase removed its worktree backup (normal preparation can have an earlier snapshot, so the repair must retain or verify that protection at replacement). Reproduction artifacts: file:explicit:faa57b2aa47b15390dc014a6 and file:explicit:420fcdba7996185fe33a2341. These are unfinished epic safety contracts, not follow-up tasks. A medium tale will repair them, verify the combined tree with just check, recheck drift/descendants, and finish this epic closeout in its own coding turn; no wait for its eventual commit or CI.

[2026-12-07T01:35:09Z · sase-1wq.land] Verified all original phases and notes: origin restoration remains pinned to matching sase-core 0a0f934; failed-slot exclusion and diagnostics, preservation before replacement or reset, finalizer baseline backstop, raw-tooling commit detection, and memory_init_in_agent=defer remain intact. Repaired required preservation to bundle every threatened local ref (branches, tags, detached HEAD, recovery refs, and stashes) and fail closed on unreadable refs or probes; protected linked sidecar and reclone paths with origin restoration, bundles, verified worktree snapshots, nested preservation, or whole-checkout quarantine; finalizer now recognizes authoritative linked-clone metadata and creates a typed obligation/failure when the baseline cannot be restored. Focused selection passed 174 tests; sase tool run check passed. Re-fetched origin/master at ce234382f4: 4a384b9088 only split init-memory tests and ce234382f4 adds the blog converter/docs checks; neither changes workspace/finalizer behavior. Reconfirmed all four phases closed and no epic symbols. Follow-up remains on existing flake task sase-1vm: phase-2 evidence was added there, with no duplicate task or independent +1; no proposal was discarded.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wq.1](sase-1wq.1.md) | Restore a missing origin on managed checkouts | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [sase-1wq.2](sase-1wq.2.md) | Skip slots that fail materialization | ✓ closed | small | 2026-12-06 | 1 | 1 |
| [sase-1wq.3](sase-1wq.3.md) | Preserve local-only commits before replacing or resetting a checkout | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [sase-1wq.4](sase-1wq.4.md) | Fail closed when a managed checkout has no remote baseline | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wq: Managed workspaces survive a lost origin without stranding or destroying work [closed]"]
    n1["sase-1wq.1: Restore a missing origin on managed checkouts [closed]"]
    n2["sase-1wq.2: Skip slots that fail materialization [closed]"]
    n3["sase-1wq.3: Preserve local-only commits before replacing or resetting a checkout [closed]"]
    n4["sase-1wq.4: Fail closed when a managed checkout has no remote baseline [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wq.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.1.md) | [sase-1wq.1](sase-1wq.1.md) | 2 |
| [bbugyi200.athena.sase-1wq.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.2/README.md) | [sase-1wq.2](sase-1wq.2.md) | 1 |
| [bbugyi200.athena.sase-1wq.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.3/README.md) | [sase-1wq.3](sase-1wq.3.md) | 1 |
| [bbugyi200.athena.sase-1wq.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.4.md) | [sase-1wq.4](sase-1wq.4.md) | 1 |
| [bbugyi200.athena.sase-1wq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.land.md) | [sase-1wq](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`54b6b0b`](https://github.com/sase-org/sase/commit/54b6b0b64322e5204e62fedaef7aca24b9a2cb4b) | fix(workspaces): skip slots after materialization failures | [sase-1wq.2](sase-1wq.2.md) | 2026-12-06 16:11:25 EST |
| sase | [`8c836e2`](https://github.com/sase-org/sase/commit/8c836e29fdc43345cb48a2d8afe7b52e5f88c7e3) | fix(workspace): preserve local commits before checkout replacement | [sase-1wq.3](sase-1wq.3.md) | 2026-12-06 16:27:30 EST |
| sase-core | [`sase-core@0a0f934`](https://github.com/sase-org/sase-core/commit/0a0f93414f97c48ce9c7c59115b5eecb4dd92a5f) | feat(managed-origin): restore missing origin from primary URL | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:52:59 EST |
| sase | [`916f8cd`](https://github.com/sase-org/sase/commit/916f8cd1a33982e49fd8add69a6eca76d434f0a2) | feat(workspace): restore missing origin on managed checkouts | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:53:59 EST |
| sase | [`1b704fa`](https://github.com/sase-org/sase/commit/1b704fa41f5ddda525ef05a1da0ca268da47ea30) | feat(commit): fail closed when a managed checkout has no remote baseline | [sase-1wq.4](sase-1wq.4.md) | 2026-12-06 18:40:53 EST |
| sase | [`db3fc67`](https://github.com/sase-org/sase/commit/db3fc674f93fee3d139125ec43eb88ff70275059) | fix(workspaces): preserve history during managed repair | [sase-1wq](README.md) | 2026-12-06 20:38:48 EST |
| sase--plans | [`sase--plans@31460d8`](https://github.com/sase-org/sase--plans/commit/31460d8b43fadc4efe9d4800a8e8dbf45d2ea624) | docs(plans): mark origin loss plans done | [sase-1wq](README.md) | 2026-12-06 20:39:50 EST |
