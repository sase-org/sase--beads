# Bead: sase-1zt.1 — Add Carbon and make Hydrogen the Antigravity tier default

[Bead Pages](../README.md) / [sase-1zt](README.md) / sase-1zt.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.71.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.71.plan.md) · **Assignee:** `sase-1zt.1` · **Size:** medium
**Created:** 2026-12-17 09:33:50 EST · **Closed:** 2026-12-17 10:26:45 EST
**Plan:** [202612/gem\_over\_grok.md](https://github.com/sase-org/sase--plans/blob/main/202612/gem_over_grok.md)

## Description

catalog: synchronize models, access notices, escalation rank, usage coverage and the Carbon display name in sase.

## Notes

[2026-12-17T15:26:45Z · sase-1zt.1--2] Catalog phase verified: Carbon tiers added with Hydrogen as Antigravity default, escalation top-models include agy/gemini-4-carbon-high with rank coverage, Carbon display name/short aliases, usage coverage, and docs (agents.md, agy.md, models.md) updated. Fixed two catalog-drift tests missed by 52d2b9b: strand eligibility top-models expectation and effort-hide test moved to advisory-free hydrogen-high (Flash now Enterprise-only with info marker). Prior just check symvision failure was a stale cached sase-bob clone missing HostCompletion; cleared cache and symvision passes. Epic-symbols empty; parent epic left open.

## Dependencies

- **Blocks:** [sase-1zt.2](sase-1zt.2.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zt.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zt.1.md) | [sase-1zt.1](sase-1zt.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`52d2b9b`](https://github.com/sase-org/sase/commit/52d2b9b3ad301c83629546bdae0e5fe7f8b057d3) | feat(models): add Carbon tiers and make Hydrogen the Antigravity default | [sase-1zt.1](sase-1zt.1.md) | 2026-12-17 10:13:21 EST |
| sase | [`c7e9ead`](https://github.com/sase-org/sase/commit/c7e9eadf5d0608a95b62492b18ebaf0034892c69) | fix(tests): sync catalog-drift expectations for Carbon top-model and hydrogen effort-hide | [sase-1zt.1](sase-1zt.1.md) | 2026-12-17 10:28:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zt.1--1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1zt.1--2][1] | inspect catalog phase bead before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zt.1.md

<!-- sase:referenced-by:end -->
