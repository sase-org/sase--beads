# Bead: sase-252.1.2 — One rule for what comes back

[Bead Pages](../README.md) / [sase-252.1](sase-252.1.md) / sase-252.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-252.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-252.plan.md) · **Assignee:** `sase-252.1.2` · **Size:** medium
**Created:** 2026-12-26 11:37:10 EST · **Closed:** 2026-12-26 13:21:12 EST
**Plan:** [202612/seamless\_reboots.md](https://github.com/sase-org/sase--plans/blob/main/202612/seamless_reboots.md)

## Description

rules: add the pure sase-core rule that decides what happens to each agent before and after a restart, plus the restart record, with Python bindings.

## Notes

[2026-12-26T18:21:03Z · sase-252.1.2] PROPOSED FOLLOW-UP: the pytest temp-leak guard blames the suite for files that other agents write — in tool run fbd6827cd4e489ebc3f2562f884677b4 all 70897 tests passed, but the stage exited 1 because agent sase-23j.1.3 wrote six scratch files (final_ctx.json, mkgate.py, testwatch.sh, ...) straight into the shared ~/.cache/sase/tmp during the 23-minute run. The guard could ignore entries that no process of the suite created. No existing bead found; sase-15x is a different leak.

[2026-12-26T18:21:12Z · sase-252.1.2] Added sase_core::machine_restart (pure, no I/O): machine_restart_before and machine_restart_after give each agent a verdict, a stable reason and plain text; machine_restart_begin, _boot, _advance and _is_active keep the versioned restart record. Python calls them through sase.core.machine_restart_facade. For later phases: a verdict's 'how' says how a held agent comes back (start, continue, hand_over); an unreadable fact gives needs_user plus missing_fact; a planned pause needs continue_agreed and work_saved to continue; stop_requested must leave out the kill intent that a pause writes for itself; 'repeated' means the machine booted within 10 minutes of the last recovery start or launch, and holds everything. Verified: sase-core 'sase tool run check' passed (run 687725836a34d6dbc034411a59cbedb8) with 35 new rule and record tests plus 3 binding tests; they cover every table row for planned, plain and crash restarts, a canceled bead, a remote agent, unreadable facts, a repeated restart and every illegal state change. In sase, 5 facade tests pass through the real binding, every lint stage passed and all 70897 tests passed; the check run still exited 1 only because the temp-leak guard saw scratch files from agent sase-23j.1.3 (see the follow-up note). The six facade functions have --epic-symbol rows keyed to sase-252.1.5 and sase-252.1.8, which should drop them.

## Dependencies

- **Blocks:** [sase-252.1.5](sase-252.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.2/README.md) | [sase-252.1.2](sase-252.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5e4d03f`](https://github.com/sase-org/sase-core/commit/5e4d03fbe0e10f5d045181a85ef1ea13951f0623) | feat(machine-restart): decide which agents come back after a restart | [sase-252.1.2](sase-252.1.2.md) | 2026-12-26 13:22:15 EST |
| sase | [`35f95fc`](https://github.com/sase-org/sase/commit/35f95fcafb71ae138062d1b5dc1114d41ad7d265) | feat(core): add the machine-restart facade | [sase-252.1.2](sase-252.1.2.md) | 2026-12-26 13:23:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--2][1] | See which reboot phases are landing during the release window | 2 |
| read-by | [agent:sase-252.1.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.4][3] | What rules facts exist for boots and stops | 1 |
| read-by | [agent:sase-252.1.land][4] | Need the child scope and notes | 1 |
| read-by | [agent:sase-26h.1.6--5][5] | Find the recorded follow-up about the leak guard blaming other agents' files | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.land.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.1.6.md

<!-- sase:referenced-by:end -->
