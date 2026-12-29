# Bead: sase-26h.1.2 — Standing task and run rules in the bead store

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.2` · **Size:** medium
**Created:** 2026-12-27 23:42:08 EST · **Closed:** 2026-12-28 01:32:24 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

core-beads: in sase-core, add the rules for standing tasks and runs: one open run, who may close, pause or resume, +1 without triage, starting, settling, and finding runs by index.

## Notes

[2026-12-28T05:09:59Z · sase-26h.1.2] For beads-cli, record and brakes, sase_core_rs exposes bead_standing_pause(beads_dir, issue_id, reason, now=None, origin=None), bead_standing_resume(beads_dir, issue_id, now=None, origin=None), bead_standing_start(beads_dir, request, origin=None), bead_standing_hold(beads_dir, external_ref, now=None, origin=None), bead_standing_settle(beads_dir, run_id, request, origin=None), and bead_runs(beads_dir, issue_id, limit=20) returning {runs, total}. See bead/standing.rs for the two request wires. Start uses standing_id, title, size and the full job-run: external_ref. Set ready=true and created_by for a request. Promote with the same ref or pass request_id with a new job ref. Hold looks up the published ID by external_ref. Settlement takes verdict, summary, verify and either evidence or no_evidence, with optional pause_reason. Set human, bridge, host or agent origin explicitly.

[2026-12-28T06:32:07Z · sase-26h.1.2] PROPOSED FOLLOW-UP: Already tracked by sase-22r — sase tool run check 31b6da17964f02933411bc141ba29084 reported no_new_failures with 3 KNOWN disk inventory failures (witness 0831b507b3bddab462424ad41102830a). Reproduced all three on clean sase 24a46895d9 in tests/core/test_disk_footprint_inventory.py at lines 227, 396 and 575. Host Git mirror cache inflated the fixture total and hid the unattributed rows. All 15 tests passed with isolated XDG_CACHE_HOME.

[2026-12-28T06:32:24Z · sase-26h.1.2] Implemented the standing lifecycle, run index and PyO3 bindings in sase-core. Full sase-core check 234c6502cdc872f6a02f3a2677e258bc passed. Verified cached and replay stores, legacy JSONL, +1 replay, origin and delivery guards, competing starts and pending requests, bridge claims, publication renumbering, repeated holds, atomic settlement and retries for all four verdicts. No epic symbols remain. Main sase check had only the three known sase-22r failures documented in the follow-up. No sase callers or pin changed in this phase.

## Dependencies

- **Blocks:** [sase-26h.1.4](sase-26h.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.2/README.md) | [sase-26h.1.2](sase-26h.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0e5a669`](https://github.com/sase-org/sase-core/commit/0e5a6694caad2d88738f8fee5a9daad4cdd89b48) | feat(bead): enforce standing task and run lifecycles | [sase-26h.1.2](sase-26h.1.2.md) | 2026-12-28 01:33:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-26h.1.4][2] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.8][3] | Sibling landing state for the TUI phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md

<!-- sase:referenced-by:end -->
