# Bead: sase-72 — Finish and land project and ChangeSpec statistics

[Bead Pages](../README.md) / sase-72

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-19 00:08:17 EDT · **Closed:** 2026-07-19 02:06:02 EDT
**Plan:** [202607/finish\_statistics\_project\_changespec\_epic.md](https://github.com/sase-org/sase--plans/blob/main/202607/finish_statistics_project_changespec_epic.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/finish_statistics_project_changespec_epic.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/finish_statistics_project_changespec_epic.md

<!-- sase:links:end -->

## Description

The project and ChangeSpec statistics epic is installable against a released Rust core, project-filtered plan and question summaries are truthful, and sase-70 is closed only after current-main integration and full validation.

## Notes

[2026-07-19T06:12:53Z · bryanbugyi34@gmail.com] COMMIT: ca94a31

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-72.1](sase-72.1.md) | Publish the statistics wire contract | ✓ closed | small | 2026-07-19 | 0 | 0 |
| [sase-72.2](sase-72.2.md) | Correct filtered plan and question counters | ✓ closed | small | 2026-07-19 | 1 | 1 |
| [sase-72.3](sase-72.3.md) | Revalidate and land sase-70 | ✓ closed | small | 2026-07-19 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-72: Finish and land project and ChangeSpec statistics [closed]"]
    n1["sase-72.1: Publish the statistics wire contract [closed]"]
    n2["sase-72.2: Correct filtered plan and question counters [closed]"]
    n3["sase-72.3: Revalidate and land sase-70 [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-72.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-72.2/README.md) | [sase-72.2](sase-72.2.md) | 1 |
| [bbugyi200.athena.sase-72.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-72.3.md) | [sase-72.3](sase-72.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`81dcef9`](https://github.com/sase-org/sase/commit/81dcef937c8481425d7ba119d56831a1a31aeb15) | fix(stats): scope plan and question counters by project (sase-72.2) | [sase-72.2](sase-72.2.md) | 2026-07-19 00:24:49 EDT |
| sase | [`fae9dbb`](https://github.com/sase-org/sase/commit/fae9dbb340d7ca69ae61ffe610b29f2ed9e8dc21) | test(chop): isolate result-file contract tests (sase-72.3) | [sase-72.3](sase-72.3.md) | 2026-07-19 01:44:57 EDT |
| sase--plans | [`sase--plans@95adcd1`](https://github.com/sase-org/sase--plans/commit/95adcd1f075e7d97e01366b4206914c5f2fa467e) | docs: mark statistics ChangeSpec plan done (sase-72.3) | [sase-72.3](sase-72.3.md) | 2026-07-19 01:45:18 EDT |
