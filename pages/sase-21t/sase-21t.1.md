# Bead: sase-21t.1 — Repair the four deterministic Master Gate failures

[Bead Pages](../README.md) / [sase-21t](README.md) / sase-21t.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.1` · **Size:** small
**Created:** 2026-12-20 16:49:49 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

## Description

gate-fixes: land one commit that clears the lint, shard 1, shard 4 (Python 3.12) and shard 7 failures of Master Gate run 50658521779 on master 76a9dce932: split tests/test_bead/test_work_sase_block.py under 1000 lines, use the canonical %macros_enabled directive in tests/test_directive_edit.py, make the pending-gate zero-I/O header test hermetic and version-independent, and defer the sase.workflows.commit.workflow_resume import so the TUI first-paint footprint is strictly under its unchanged cap.

## Dependencies

- **Blocks:** [sase-21t.2](sase-21t.2.md) ◐ · ⧖ 2026-12-20
- **Blocks:** [sase-21t.3](sase-21t.3.md) ◐ · ⧖ 2026-12-20
