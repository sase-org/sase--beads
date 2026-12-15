# Bead: sase-83 — Provider-aware comprehensive update experience

[Bead Pages](../README.md) / sase-83

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 10:22:42 EDT · **Closed:** 2026-07-20 12:47:48 EDT
**Plan:** [202607/agent\_cli\_update\_awareness.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_update_awareness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/agent_cli_update_awareness.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/agent_cli_update_awareness.md

<!-- sase:links:end -->

## Description

ACE's cached startup and periodic update checks include supported agent CLI providers without adding UI-thread or per-tick network cost, and the global ,U action safely updates exactly the provider CLIs identified by the latest completed background check while presenting a distinct, polished update state.

## Notes

[2026-07-20T17:40:25Z · bryanbugyi34@gmail.com] COMMIT: df4c84813

[2026-07-30T22:11:19Z · bryanbugyi34@gmail.com] [2026-07-20T17:23:43Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 6aef0c29

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-83.1](sase-83.1.md) | Provider-aware background update snapshot | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-83.2](sase-83.2.md) | Snapshot-gated comprehensive update flow | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-83.3](sase-83.3.md) | Distinct update surfaces and release validation | ✓ closed | small | 2026-07-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-83: Provider-aware comprehensive update experience [closed]"]
    n1["sase-83.1: Provider-aware background update snapshot [closed]"]
    n2["sase-83.2: Snapshot-gated comprehensive update flow [closed]"]
    n3["sase-83.3: Distinct update surfaces and release validation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-83.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-83.1.md) | [sase-83.1](sase-83.1.md) | 1 |
| [bbugyi200.athena.sase-83.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-83.2.md) | [sase-83.2](sase-83.2.md) | 1 |
| [bbugyi200.athena.sase-83.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-83.3/README.md) | [sase-83.3](sase-83.3.md) | 1 |
| [bbugyi200.athena.sase-83.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-83.land.md) | [sase-83](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c0d68a4`](https://github.com/sase-org/sase/commit/c0d68a4f21a7fdac281094d8823eef4b1e08294e) | feat(updates): track provider CLI update candidates (sase-83.1) | [sase-83.1](sase-83.1.md) | 2026-07-20 10:57:32 EDT |
| sase | [`c82006b`](https://github.com/sase-org/sase/commit/c82006bdca22a7c010d933923a1fcddbd4ac288a) | feat(ace): add snapshot-gated comprehensive updates (sase-83.2) | [sase-83.2](sase-83.2.md) | 2026-07-20 11:42:41 EDT |
| sase | [`bf84d7b`](https://github.com/sase-org/sase/commit/bf84d7b25424511fd98f44e7f302d0a8235f1022) | feat(updates): distinguish agent CLI update status (sase-83.3) | [sase-83.3](sase-83.3.md) | 2026-07-20 12:39:51 EDT |
| sase--plans | [`sase--plans@6aef0c2`](https://github.com/sase-org/sase--plans/commit/6aef0c29600078006a20b80bf1ca322907ce91f9) | docs: mark provider-aware update epic done (sase-83) | [sase-83](README.md) | 2026-07-20 13:23:43 EDT |
| sase | [`1227d91`](https://github.com/sase-org/sase/commit/1227d918817639a90a291c953cc6da21e3ea3f72) | test: restore review-runner environment isolation (sase-83) | [sase-83](README.md) | 2026-07-20 13:40:28 EDT |
