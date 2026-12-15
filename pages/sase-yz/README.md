# Bead: sase-yz — Usage collector health and vendor-drift resilience

[Bead Pages](../README.md) / sase-yz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0hd.f1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0hd.f1.md) · **Assignee:** `sase-yz.land`
**Created:** 2026-09-09 12:39:14 EDT
**Plan:** [202609/usage\_collector\_health\_and\_drift\_resilience.md](https://github.com/sase-org/sase--plans/blob/main/202609/usage_collector_health_and_drift_resilience.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/usage_collector_health_and_drift_resilience.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/usage_collector_health_and_drift_resilience.md

<!-- sase:links:end -->

## Description

Provider usage collection classifies and survives vendor CLI drift, exposes an honest per-collector health state derived from failure streaks, and ACE shows a calm, distinct visual indicator whenever a collector is failing consistently.

## Notes

[2026-09-14T01:59:58Z · sase-zt.6.5.land] DISCOVERED ISSUE: PROPOSED BY sase-zt.6.5.3 note #6. Current selection-health reports tests/test_usage_probe_codex.py::test_registered_hook_runs_through_isolated_probe from dirty-tree full-lane records; it passed the phase final full test-cost run. No exact task matched. Routed here because this active epic owns collector probe health and vendor-drift resilience; this is historical gate evidence, not a fresh reproduction.

[2026-09-14T02:06:00Z · sase-zt.6.5.land] NODE-ID UPDATE for the sase-zt.6.5.3 note #6 proposal routed here: the current collectable ID is tests/llm_provider/test_codex_usage_probe.py::test_registered_hook_runs_through_isolated_probe.

[2026-09-26T18:32:44Z · sase-19x.land] DISCOVERED ISSUE: Proposed by sase-19x.5 note #4 during an unrelated full-suite check: tests/llm_provider/test_grok_usage_probe.py::test_grok_usage_probe_omitted_zero_unified_weekly_is_complete and ::test_grok_usage_probe_omitted_zero_unified_monthly_and_explicit_zero failed under loaded parallel execution and passed focused on the unchanged tree. These omitted-zero probe tests were added by the usage collector work (afc52262f4, with later db535fabda fix); active epic sase-yz owns collector probe resilience. Fail rate unknown beyond this full-suite fail/focused pass.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-yz.1](sase-yz.1.md) | Collector health domain model in the Rust core | ✓ closed | medium | 2026-09-09 | 1 | 2 |
| [sase-yz.2](sase-yz.2.md) | Drift-classifying probe strategies for all collectors | ✓ closed | medium | 2026-09-09 | 1 | 1 |
| [sase-yz.3](sase-yz.3.md) | Collector health in the usage CLI and doctor | ✓ closed | small | 2026-09-09 | 1 | 1 |
| [sase-yz.4](sase-yz.4.md) | Failing-collector indicator across ACE surfaces | ✓ closed | medium | 2026-09-09 | 1 | 1 |
| [sase-yz.5](sase-yz.5.md) | Integrated verification, live smoke, and docs | ✓ closed | small | 2026-09-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-yz: Usage collector health and vendor-drift resilience [in_progress]"]
    n1["sase-yz.1: Collector health domain model in the Rust core [closed]"]
    n2["sase-yz.2: Drift-classifying probe strategies for all collectors [closed]"]
    n3["sase-yz.3: Collector health in the usage CLI and doctor [closed]"]
    n4["sase-yz.4: Failing-collector indicator across ACE surfaces [closed]"]
    n5["sase-yz.5: Integrated verification, live smoke, and docs [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-yz.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yz.1/README.md) | [sase-yz.1](sase-yz.1.md) | 2 |
| [bbugyi200.athena.sase-yz.2](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-yz.2.md) | [sase-yz.2](sase-yz.2.md) | 1 |
| [bbugyi200.athena.sase-yz.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yz.3/README.md) | [sase-yz.3](sase-yz.3.md) | 1 |
| [bbugyi200.athena.sase-yz.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yz.4/README.md) | [sase-yz.4](sase-yz.4.md) | 1 |
| [bbugyi200.athena.sase-yz.5](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-yz.5.md) | [sase-yz.5](sase-yz.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7a4fb21`](https://github.com/sase-org/sase/commit/7a4fb2149a1d308299d968f0f3d7c477c72dbaec) | feat(usage): accept vendor drift reason | [sase-yz.1](sase-yz.1.md) | 2026-09-09 14:23:37 EDT |
| sase-core | [`sase-core@fcd4b4e`](https://github.com/sase-org/sase-core/commit/fcd4b4e9b955e6c2073b663712627ca5433eaad5) | feat(provider-usage): expose collector health | [sase-yz.1](sase-yz.1.md) | 2026-09-09 14:26:58 EDT |
| sase | [`0879bfe`](https://github.com/sase-org/sase/commit/0879bfe5fddb08db00fb7ce1b117979286909ee9) | feat(usage): show collector health in CLI and doctor | [sase-yz.3](sase-yz.3.md) | 2026-09-09 15:47:07 EDT |
| sase | [`afc5226`](https://github.com/sase-org/sase/commit/afc52262f4dcaa9b4144c772c8795b3373870230) | feat(usage): add drift-classifying probe strategies | [sase-yz.2](sase-yz.2.md) | 2026-09-09 20:32:47 EDT |
| sase | [`41f8dfe`](https://github.com/sase-org/sase/commit/41f8dfe615da3d7085eed9abae80e88600138764) | feat(ace): show failing collector usage health | [sase-yz.4](sase-yz.4.md) | 2026-09-09 22:52:47 EDT |
| sase | [`5aef515`](https://github.com/sase-org/sase/commit/5aef515e688e98736a9a0417e39fb28923a9aa28) | docs(usage): document collector health and land health-verify | [sase-yz.5](sase-yz.5.md) | 2026-09-10 05:23:57 EDT |
