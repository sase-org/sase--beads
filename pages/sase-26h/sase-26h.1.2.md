# Bead: sase-26h.1.2 — Standing task and run rules in the bead store

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.2` · **Size:** medium
**Created:** 2026-12-27 23:42:08 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

core-beads: in sase-core, add the rules for standing tasks and runs: one open run, who may close, pause or resume, +1 without triage, starting, settling, and finding runs by index.

## Notes

[2026-12-28T05:09:59Z · sase-26h.1.2] For beads-cli, record and brakes, sase_core_rs exposes bead_standing_pause(beads_dir, issue_id, reason, now=None, origin=None), bead_standing_resume(beads_dir, issue_id, now=None, origin=None), bead_standing_start(beads_dir, request, origin=None), bead_standing_hold(beads_dir, external_ref, now=None, origin=None), bead_standing_settle(beads_dir, run_id, request, origin=None), and bead_runs(beads_dir, issue_id, limit=20) returning {runs, total}. See bead/standing.rs for the two request wires. Start uses standing_id, title, size and the full job-run: external_ref. Set ready=true and created_by for a request. Promote with the same ref or pass request_id with a new job ref. Hold looks up the published ID by external_ref. Settlement takes verdict, summary, verify and either evidence or no_evidence, with optional pause_reason. Set human, bridge, host or agent origin explicitly.

## Dependencies

- **Blocks:** [sase-26h.1.4](sase-26h.1.4.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.2/README.md) | [sase-26h.1.2](sase-26h.1.2.md) | 0 |
