# Bead: sase-229.2 — Render sections in the bead CLI, agent reads and swarm briefs

[Bead Pages](../README.md) / [sase-229](README.md) / sase-229.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a0.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.a0.plan.md) · **Assignee:** `sase-229.2` · **Size:** medium
**Created:** 2026-12-21 15:41:20 EST · **Closed:** 2026-12-21 18:41:32 EST
**Plan:** [202612/bob\_task\_section.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_section.md)

## Description

cli-and-agents: in sase, ratchet the core pin, add the shared section adapter, and render sections in show, read, JSON, search, swarm briefs, completion summaries and run protection.

## Notes

[2026-12-21T23:41:15Z · sase-229.2] PROPOSED FOLLOW-UP: Refresh the ephemeral workspace Rust build before verify — installed sase-core-rs 0.44.2 lacks 13 bindings (including analyze_sase_block and render_task_type_sections), so test_work_sase_swarm and just check scoped tests fail until just install-venv rebuilds from sase-core; failure is pre-existing and unrelated to cli-and-agents changes

[2026-12-21T23:41:32Z · sase-229.2] cli-and-agents done: section adapter plus markdown helper and multi-line fallback in task_types/body.py, schema role section plus quoted_data with regen config docs and plugin-api note, show plain versus read quoted sections above Description plus task_type_sections JSON, swarm brief fenced sections ahead of description with title dedup, bead_display prefers title with sections, search prose field plus Rust-mirror snippet, run protection scans typed fields. Verified: ruff clean, mypy clean on 12 files, 42 task-type/bead-display tests pass, mocked section checks for show/read/JSON/swarm/search all pass; full just check blocked by stale prebuilt wheel (recorded as follow-up); epic-symbols clean

## Dependencies

- **Depends on:** [sase-229.1](sase-229.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-229.3](sase-229.3.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-229.4](sase-229.4.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [sase-229.6](sase-229.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-229.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.2/README.md) | [sase-229.2](sase-229.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`40e4faf`](https://github.com/sase-org/sase/commit/40e4faf16f679fba47d5eef7aa7b0e99d735bd5c) | feat(beads): render task-type sections in CLI, reads, swarm and protection | [sase-229.2](sase-229.2.md) | 2026-12-21 18:44:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-229.2][1] | Need full details including notes and design | 3 |
| read-by | [agent:sase-229.4][2] | Check notes the prior phase left for detail-surfaces | 1 |
| read-by | [agent:sase-229.6][3] | Prior phase notes for the writer phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.6/README.md

<!-- sase:referenced-by:end -->
