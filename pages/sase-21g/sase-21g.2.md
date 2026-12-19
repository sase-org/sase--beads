# Bead: sase-21g.2 — Pin the core revision and expose pending\_gate\_kind in SASE host\_completion

[Bead Pages](../README.md) / [sase-21g](README.md) / sase-21g.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1om--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1om.md) · **Assignee:** `sase-21g.2` · **Size:** medium
**Created:** 2026-12-19 10:11:01 EST · **Closed:** 2026-12-19 12:28:25 EST
**Plan:** [202612/fix\_needs\_review\_after\_plan\_approval.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_needs_review_after_plan_approval.md)

## Description

host: advance sase-core-revision.txt past phase core, thread additive pending_gate_kind through sase.agent.host_completion, and prove real gate-turn and monitor-turn shapes with the compiled Rust binding.

## Notes

[2026-12-19T16:37:43Z · sase-21g.2] Pinned sase-core-revision.txt at 98356c9e (sase-21g.1). Added HostCompletion.pending_gate_kind (needs_you only). Real compiled-binding gate/monitor tests in tests/test_host_completion_gates.py; sase-20w.2 liveness test kept. Targeted pytest 31 passed; just fix done; epic-symbols clean.

[2026-12-19T17:28:25Z · sase-21g.2--mon-0] Closed by explicit `sase stitch create -B close` after create_commit landed 8d1bda49e1 ("feat(host-completion): pin core and expose pending_gate_kind"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-21g.2` if more work remains.

## Dependencies

- **Depends on:** [sase-21g.1](sase-21g.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-21g.3](sase-21g.3.md) ◐ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.2.md) | [sase-21g.2](sase-21g.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8d1bda4`](https://github.com/sase-org/sase/commit/8d1bda49e12a843149e17192c83fe8dd0232f3fd) | feat(host-completion): pin core and expose pending\_gate\_kind | [sase-21g.2](sase-21g.2.md) | 2026-12-19 12:27:45 EST |
