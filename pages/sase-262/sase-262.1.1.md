# Bead: sase-262.1.1 — Pacing rule in sase-core

[Bead Pages](../README.md) / [sase-262.1](sase-262.1.md) / sase-262.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-262.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-262.plan.md) · **Assignee:** `sase-262.1.1` · **Size:** medium
**Created:** 2026-12-27 17:27:31 EST · **Closed:** 2026-12-27 18:46:56 EST
**Plan:** [202612/usage\_pacing.md](https://github.com/sase-org/sase--plans/blob/main/202612/usage_pacing.md)

## Description

core: add the pure pacing rule, its config validation, the Python bindings, and the model_pacing scan field to sase-core.

## Notes

[2026-12-27T23:46:56Z · sase-262.1.1] Implemented the pure weekly pacing rule and settings validation in sase-core, with provider_usage_validate_pacing_config(pacing, known_providers) and provider_usage_project_pacing(request). The request takes snapshot, now, known_providers, optional pacing, and sizes keyed by bare size, with provider/model/effort/availability on each entry. Preview works while off. Full and compact scans preserve model_pacing. Verified all five live picks, exact thresholds, preference ties, stale and scoped limits, reserve fallback, validation, PyO3 round trip and scan tests. sase tool run check passed in sase-core (2b9131e26b8bc25614a7e6b417e857bb), git diff --check clean, no epic symbols. The preview phase owns the revision pin and Python callers.

## Dependencies

- **Blocks:** [sase-262.1.2](sase-262.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-262.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.1/README.md) | [sase-262.1.1](sase-262.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d8e891b`](https://github.com/sase-org/sase-core/commit/d8e891bb49dd198b09cf5367ced484de2cbbd644) | feat(provider-usage): pace size alias choices against weekly allowances | [sase-262.1.1](sase-262.1.1.md) | 2026-12-27 18:47:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-262.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-262.1.2][2] | Locate the landed core binding revision and any integration constraints for preview | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.2/README.md

<!-- sase:referenced-by:end -->
