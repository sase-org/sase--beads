# Bead: sase-262.1.2 — Settings and sase usage pace

[Bead Pages](../README.md) / [sase-262.1](sase-262.1.md) / sase-262.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-262.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-262.plan.md) · **Assignee:** `sase-262.1.2` · **Size:** medium
**Created:** 2026-12-27 17:27:32 EST · **Closed:** 2026-12-27 20:00:40 EST
**Plan:** [202612/usage\_pacing.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_pacing.md)

## Description

preview: move the core pin, parse the preference and reserve settings, and ship the read-only sase usage pace table.

## Notes

[2026-12-28T00:59:56Z · sase-262.1.2] PROPOSED FOLLOW-UP: Track stale Symvision external-repo cache under sase-20b — sase tool run check 9fd426aee8b4974ed505c9058ac8d7f4 stopped on six missing sase-bob references in agent/host_completion.py, agent/bead_binding.py and bead/approved_launch.py. Clean HEAD 5e109df865 reproduced all six errors verbatim without the linked checkout. After sase repo open sase-bob (9359263), just _lint-symvision passed on the changed tree.

[2026-12-28T01:00:40Z · sase-262.1.2] Pinned sase-core d8e891bb49dd and added llm_provider.pacing.prefer and reserve_percent plus the read-only sase usage pace preview. Verified live, plain, filtered JSON and scratch-config output, including the five example picks, manual controls, edited pools, missing readings, and unchanged usage, override, disable and rotation data. 197 focused tests passed, as did docs, validation and git diff --check. The repository check stopped before the full suite at the clean-base Symvision failure recorded against sase-20b. The same lint passed with sase-bob opened. No epic symbols remain. Launch behavior and the enabled setting are reserved for routing.

## Dependencies

- **Depends on:** [sase-262.1.1](sase-262.1.1.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-262.1.3](sase-262.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-262.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.2/README.md) | [sase-262.1.2](sase-262.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`670db69`](https://github.com/sase-org/sase/commit/670db69ab501c714718f438000807da85bcf6474) | feat(usage): preview size alias picks from weekly provider allowances | [sase-262.1.2](sase-262.1.2.md) | 2026-12-27 20:02:22 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-262.1.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.2/README.md

<!-- sase:referenced-by:end -->
