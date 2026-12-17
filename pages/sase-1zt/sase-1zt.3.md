# Bead: sase-1zt.3 — Add the optional research lead pool and remove automatic Grok

[Bead Pages](../README.md) / [sase-1zt](README.md) / sase-1zt.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.71.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.71.plan.md) · **Assignee:** `sase-1zt.3` · **Size:** small
**Created:** 2026-12-17 09:33:51 EST · **Closed:** 2026-12-17 12:13:12 EST
**Plan:** [202612/gem\_over\_grok.md](https://github.com/sase-org/sase--plans/blob/main/202612/gem_over_grok.md)

## Description

swarm: add the researchers bucket alias, update image and optional researcher settings, and test expanded roles in sase-research-artifacts.

## Notes

[2026-12-17T17:13:12Z · sase-1zt.3] Swarm phase landed in sase-research-artifacts: @xxl lead pool (equal Fable/Carbon, concrete Astra tail), Grok removed from @image, grok_model 4.7, Hydrogen fallback advice; docs updated. Verified: sase tool run check exit 0 (188 passed), isolated probe showed merged @xxl/@image resolve valid with 0,1,0,1 rotation, single-eligible serve, Astra fallback.

## Dependencies

- **Depends on:** [sase-1zt.2](sase-1zt.2.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1zt.4](sase-1zt.4.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zt.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zt.3/README.md) | [sase-1zt.3](sase-1zt.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-research-artifacts | [`sase-research-artifacts@b9aecfc`](https://github.com/sase-org/sase-research-artifacts/commit/b9aecfc0f998a765005288385bf9bcb768efc0fb) | feat(research-artifacts): add balanced @xxl lead pool and rework @image routing | [sase-1zt.3](sase-1zt.3.md) | 2026-12-17 12:14:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zt.3][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zt.3/README.md

<!-- sase:referenced-by:end -->
