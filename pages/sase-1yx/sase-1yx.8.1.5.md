# Bead: sase-1yx.8.1.5 — sase-bob · #agent\_plan lifecycle, sase bob preview, and life-area sentinel check

[Bead Pages](../README.md) / [sase-1yx.8.1](sase-1yx.8.1.md) / sase-1yx.8.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) · **Assignee:** `sase-1yx.8.1.5` · **Size:** medium
**Created:** 2026-12-17 15:30:16 EST · **Closed:** 2026-12-17 20:29:49 EST
**Plan:** [202612/bob\_loop\_epic4\_real\_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)

## Description

bridge-plan-preview: add #agent_plan intake, size=large drafting, and harvest (Needs you on plan gate, Epic · k/n child-epic progress, Failed on rejected/canceled children or withheld returns, Review only on settled delivery), plus read-only sase bob preview (--task or --note/--line) and sase bob area-check for rollout-4.

## Notes

[2026-12-18T01:29:23Z · sase-1yx.8.1.5] PROPOSED FOLLOW-UP: Repair the SASE-Bob check environment: clean-base mypy fails on three sase_api adapter API mismatches; after temporarily bypassing those, pytest setup cannot import sase.bead.approved_launch from installed SASE 0.18.1.

[2026-12-18T01:29:49Z · sase-1yx.8.1.5] Implemented plan-mode intake, large drafts, lifecycle harvest, preview and area-check commands, doctor checks, tests and docs. Ruff and formatting pass. The guarded check fails on the same three mypy adapter errors on clean base; pytest setup also lacks sase.bead.approved_launch in installed SASE 0.18.1. Follow-up recorded on this bead.

## Dependencies

- **Depends on:** [sase-1yx.8.1.4](sase-1yx.8.1.4.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.6](sase-1yx.8.1.6.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1yx.8.1.8](sase-1yx.8.1.8.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.5/README.md) | [sase-1yx.8.1.5](sase-1yx.8.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@85289a9`](https://github.com/bobs-org/sase-bob/commit/85289a91bc5a6a2420035301f9ec6e08049a3b85) | feat(bob-sase): add plan lifecycle and privacy preview commands | [sase-1yx.8.1.5](sase-1yx.8.1.5.md) | 2026-12-17 20:31:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.5][1] | Need the phase scope, notes, and design file before implementation | 2 |
| read-by | [agent:sase-1yx.8.1.6][2] | Need dependency context for #agent_plan, sase bob preview, and sentinel check | 1 |
| read-by | [agent:sase-1yx.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->
