# Bead: sase-87 — Bead-gated %wait for delegated epic phases

[Bead Pages](../README.md) / sase-87

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 11:01:43 EDT · **Closed:** 2026-07-20 14:30:04 EDT
**Plan:** [202607/bead\_gated\_wait.md](https://github.com/sase-org/sase--plans/blob/main/202607/bead_gated_wait.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/bead_gated_wait.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/bead_gated_wait.md

<!-- sase:links:end -->

## Description

A dependent epic phase agent (and the land agent) does not start just because its blocker phase agents finished: %wait gains a bead=<bead_id> kwarg that also requires the named beads to be closed, sase bead work emits both conditions for every dependency edge, and a delegated phase bead (one whose agent handed its work to an auto-approved child epic) is closed automatically when that child epic lands, so bead waits eventually resolve.

## Notes

[2026-07-20T18:43:32Z · bryanbugyi34@gmail.com] COMMIT: 891b27a9

[2026-07-30T22:11:33Z · bryanbugyi34@gmail.com] [2026-07-20T18:42:55Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: b2b25ed2c

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-87.1](sase-87.1.md) | Core upward close cascade and delegated-phase scheduling | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-87.2](sase-87.2.md) | The bead= kwarg on %wait | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-87.3](sase-87.3.md) | Bead conditions in wait resolution | ✓ closed | large | 2026-07-20 | 1 | 1 |
| [sase-87.4](sase-87.4.md) | Emit bead waits from sase bead work | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-87.5](sase-87.5.md) | Waiting surfaces and documentation | ✓ closed | small | 2026-07-20 | 1 | 3 |
| [sase-87.6](sase-87.6.md) | End-to-end delegation smoke exercises | ✓ closed | small | 2026-07-20 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-87: Bead-gated %wait for delegated epic phases [closed]"]
    n1["sase-87.1: Core upward close cascade and delegated-phase scheduling [closed]"]
    n2["sase-87.2: The bead= kwarg on %wait [closed]"]
    n3["sase-87.3: Bead conditions in wait resolution [closed]"]
    n4["sase-87.4: Emit bead waits from sase bead work [closed]"]
    n5["sase-87.5: Waiting surfaces and documentation [closed]"]
    n6["sase-87.6: End-to-end delegation smoke exercises [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-87.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-87.1.md) | [sase-87.1](sase-87.1.md) | 1 |
| [bbugyi200.athena.sase-87.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-87.2.md) | [sase-87.2](sase-87.2.md) | 1 |
| [bbugyi200.athena.sase-87.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-87.3.md) | [sase-87.3](sase-87.3.md) | 1 |
| [bbugyi200.athena.sase-87.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-87.4.md) | [sase-87.4](sase-87.4.md) | 1 |
| [bbugyi200.athena.sase-87.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-87.5/README.md) | [sase-87.5](sase-87.5.md) | 3 |
| [bbugyi200.athena.sase-87.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-87.land/README.md) | [sase-87](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@66360e2`](https://github.com/sase-org/sase-core/commit/66360e2c15e406546e3e394ddfe4863489cbcb79) | feat(beads): support delegated phase scheduling (sase-87.1) | [sase-87.1](sase-87.1.md) | 2026-07-20 11:42:07 EDT |
| sase | [`e6c865e`](https://github.com/sase-org/sase/commit/e6c865e9ab838696545d21e6509a7eb5b7d612bd) | feat(xprompt): support bead waits (sase-87.2) | [sase-87.2](sase-87.2.md) | 2026-07-20 12:01:57 EDT |
| sase | [`a874efc`](https://github.com/sase-org/sase/commit/a874efce376f5886da4795610aed55e24d769c8c) | feat: resolve waits gated by closed beads (sase-87.3) | [sase-87.3](sase-87.3.md) | 2026-07-20 12:40:56 EDT |
| sase | [`0ee641f`](https://github.com/sase-org/sase/commit/0ee641f6c047f73870a345f682e484e152321409) | feat(bead): emit bead-gated waits for epic work (sase-87.4) | [sase-87.4](sase-87.4.md) | 2026-07-20 13:19:48 EDT |
| sase--plans | [`sase--plans@a74a04e`](https://github.com/sase-org/sase--plans/commit/a74a04e581d92ed07fdb03dbe51a55e3ae228dc7) | fix(beads): preserve concurrent event-store state (sase-87.5) | [sase-87.5](sase-87.5.md) | 2026-07-20 14:00:15 EDT |
| sase-core | [`sase-core@bde6a32`](https://github.com/sase-org/sase-core/commit/bde6a322c9e9736dd0047732c9d3f610cf35f3ce) | feat(agent-scan): expose bead wait markers (sase-87.5) | [sase-87.5](sase-87.5.md) | 2026-07-20 14:01:58 EDT |
| sase | [`b040020`](https://github.com/sase-org/sase/commit/b040020913e5284e5858a49b1404151c1e07be9e) | feat(ace): surface bead-gated waits (sase-87.5) | [sase-87.5](sase-87.5.md) | 2026-07-20 14:02:49 EDT |
| sase | [`ad39415`](https://github.com/sase-org/sase/commit/ad39415ea541e357af3fa90bebbd0b58d2004a04) | fix(ace): honor bead gates when resolving waiters on kill/dismiss (sase-87) | [sase-87](README.md) | 2026-07-20 14:42:59 EDT |
| sase--plans | [`sase--plans@94186fd`](https://github.com/sase-org/sase--plans/commit/94186fd6f74f10a57d28873af02380e9ef0a0979) | docs(plans): mark bead\_gated\_wait plan done (sase-87) | [sase-87](README.md) | 2026-07-20 14:46:11 EDT |
