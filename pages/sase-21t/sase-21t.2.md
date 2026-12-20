# Bead: sase-21t.2 — Make the scheduled Full CI visual-test job green

[Bead Pages](../README.md) / [sase-21t](README.md) / sase-21t.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.2` · **Size:** medium
**Created:** 2026-12-20 16:49:50 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

## Description

visual-repair: start from the landed gate fixes, fix the two updates-indicator PNG tests that time out (restart-pending, stopwatch-overtime) and refresh every intentionally drifted ACE/pager PNG golden with just fix-tui-screenshots, inspecting each creation and update group before committing, so Full CI visual-test passes.

## Dependencies

- **Depends on:** [sase-21t.1](sase-21t.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21t.3](sase-21t.3.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21t.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.2/README.md) | [sase-21t.2](sase-21t.2.md) | 0 |
