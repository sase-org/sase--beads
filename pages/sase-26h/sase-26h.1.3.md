# Bead: sase-26h.1.3 — Job config, findings and the start decision

[Bead Pages](../README.md) / [sase-26h.1](sase-26h.1.md) / sase-26h.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26h.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26h.plan.md) · **Assignee:** `sase-26h.1.3` · **Size:** medium
**Created:** 2026-12-27 23:42:09 EST · **Closed:** 2026-12-28 01:22:53 EST
**Plan:** [202612/standing\_tasks.md](https://github.com/sase-org/sase--plans/blob/main/202612/standing_tasks.md)

## Description

core-jobs: in sase-core, accept the standing and runs job keys, let a job result list findings, and add the pure function that decides whether a run may start.

## Notes

[2026-12-28T04:57:33Z · sase-26h.1.3] Integration for record/brakes: sase_core_rs.decide_standing_start and decide_standing_verdict take schema_version 1 dicts (axe_chop/wire.rs, tests in axe_chop/tests/standing.rs). Pass recent_runs and findings as null for unknown, [] for known empty. Absence of findings in old job results is preserved. In _config_targets.py the second _validate_target_config currently removes for_each. Reattach the resolved project as for_each=[{"project": target["project"]}] for that validation, since a standing job requires a project. The record phase owns this Python glue and the CI revision pin.

[2026-12-28T06:22:53Z · sase-26h.1.3] Verified in sase-core: strict standing/runs and project overrides, optional findings and proposal items, decide_standing_start and decide_standing_verdict through registered PyO3 bindings. Tests cover inconclusive checks, one open run, 12 starts per local day including DST, approval and cancellation, interrupted retries, partial fixes, seven-day expiry, resume and pause. Full sase tool run check 9423886ad0733278ebdf81674d2f317a passed, as did git diff --check. No epic symbols remain.

## Dependencies

- **Blocks:** [sase-26h.1.5](sase-26h.1.5.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-26h.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.3/README.md) | [sase-26h.1.3](sase-26h.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6304777`](https://github.com/sase-org/sase-core/commit/6304777978b08080fb6e642816f37195527dd2ff) | feat(axe-chop): validate standing job findings and decide run starts and verdicts | [sase-26h.1.3](sase-26h.1.3.md) | 2026-12-28 01:25:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-26h.1.4][2] | Check sibling landing state for phase 4 | 1 |
| read-by | [agent:sase-26h.1.8][3] | Sibling landing state for the TUI phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.1.8/README.md

<!-- sase:referenced-by:end -->
