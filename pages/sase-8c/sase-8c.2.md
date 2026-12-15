# Bead: sase-8c.2 — Parse %wait(priority=...) and make admission priority-aware

[Bead Pages](../README.md) / [sase-8c](README.md) / sase-8c.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-8c.2` · **Size:** medium
**Created:** 2026-07-20 14:11:04 EDT · **Closed:** 2026-07-20 14:49:02 EDT
**Plan:** [202607/wait\_priority\_directive.md](https://github.com/sase-org/sase--plans/blob/main/202607/wait_priority_directive.md)

## Description

'SASE: %wait(priority=...) directive and priority-aware admission' section: parse and validate the new keyword, thread it through agent meta and the waiting marker, sort the runner-slot queue by priority ahead of wait time, and cover parsing, admission, locked-gate, and fakey e2e tests.

## Notes

[2026-07-20T18:49:38Z · bryanbugyi34@gmail.com] COMMIT: 5cb38776f

[2026-07-30T22:12:06Z · bryanbugyi34@gmail.com] [2026-07-20T18:47:48Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented priority-aware %wait admission across directive parsing, AgentInfo/agent metadata, waiting-marker resolution, scan wire, priority-first queue ordering, deferred-workspace gating, Ace completion, visual golden, and fakey e2e coverage. Verification: focused tests passed; fakey runner-slot suite 7 passed; full just test passed (19985 passed, 7 skipped); formatting, Ruff, mypy, script validation, Symvision, SASE validation, and committed-plan validation passed. Closure intentionally deferred because just check is stopped by an unchanged baseline toobig violation: tests/test_bead/test_cli_work_epic_launch.py is 1009 lines at both HEAD and worktree versus the 1000-line limit.

## Dependencies

- **Depends on:** [sase-8c.1](sase-8c.1.md) ✓ · ⧖ 2026-07-20
- **Blocks:** [sase-8c.3](sase-8c.3.md) ✓ · ⧖ 2026-07-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8c.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8c.2.md) | [sase-8c.2](sase-8c.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`46c2f06`](https://github.com/sase-org/sase/commit/46c2f0622a4998cf01e997a147df5c600ee1bae7) | feat: prioritize runner-slot wait admission (sase-8c.2) | [sase-8c.2](sase-8c.2.md) | 2026-07-20 14:49:41 EDT |
