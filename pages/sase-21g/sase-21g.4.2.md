# Bead: sase-21g.4.2 — Respect session evidence and preserve current child questions in Bob

[Bead Pages](../README.md) / [sase-21g.4](sase-21g.4.md) / sase-21g.4.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21g.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21g.land.md) · **Assignee:** `sase-21g.4.2` · **Size:** medium
**Created:** 2026-12-19 13:44:40 EST · **Closed:** 2026-12-19 13:59:01 EST
**Plan:** [202612/repair\_approval\_observations.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_approval_observations.md)

## Description

harvest: correct plan and enforced direct mapping, including fallback IDs, first graph observations and gaps after child activity. Add isolated regression tests and correct the dispatch guide.

## Notes

[2026-12-19T18:58:51Z · sase-21g.4.2] PROPOSED FOLLOW-UP: sase-bob mypy reports 7 pre-existing errors in src/bob_sase/sase_api.py and src/bob_sase/store.py (Any return, initial_attachments/create, record_return, AgentNamedLookupUnavailable, include_dead/find_named_agent, FeatureFlag.approved_launch, TaskImageSourceProvenance) that reproduce identically on clean base 8f0f5f2 with installed sase 0.18.1; harvest.py itself is mypy-clean

[2026-12-19T18:59:01Z · sase-21g.4.2] Harvest repairs verified: session priority over stale live records, spent launch-ID fallback cleared, first child gap shows Queued/Failed with Epic progress, child questions retained without timestamp refresh, direct-to-plan escalation after parent closure, dispatch guide corrected. 162 harvest tests pass including 11 new replays; ruff clean; mypy shows only the 7 pre-existing base errors recorded as follow-up.

## Dependencies

- **Blocks:** [sase-21g.4.4](sase-21g.4.4.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21g.4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.2/README.md) | [sase-21g.4.2](sase-21g.4.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@d65aeda`](https://github.com/bobs-org/sase-bob/commit/d65aeda5196efb288052f2d4723c67eeb33e3723) | fix(bob-harvest): respect session evidence and preserve child questions | [sase-21g.4.2](sase-21g.4.2.md) | 2026-12-19 14:04:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-21g.4.2][1] | Need full description notes and design link | 2 |
| read-by | [agent:sase-21g.4.4][2] | See prior phases' notes, verified commits/revisions, and remaining work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21g.4.4/README.md

<!-- sase:referenced-by:end -->
