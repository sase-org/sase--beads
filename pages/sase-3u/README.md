# Bead: sase-3u — Keep the Tier 1 Agent Index Current Across Marker Lifecycles

[Bead Pages](../README.md) / sase-3u

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-21 16:27:03 EDT · **Closed:** 2026-05-21 17:46:25 EDT
**Plan:** [202605/tier1\_agent\_index\_upkeep.md](https://github.com/sase-org/sase--plans/blob/main/202605/tier1_agent_index_upkeep.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/tier1_agent_index_upkeep.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/tier1_agent_index_upkeep.md

<!-- sase:links:end -->

## Notes

[2026-05-21T21:50:06Z · bryanbugyi34@gmail.com] COMMIT: 1106e845c

[2026-10-03T16:08:03Z · bryanbugyi34@gmail.com] 'just install' is failing for bob-mac-capture: 🔒 bob\_mac\_capture\_error.txt

[2026-10-03T16:08:57Z · bryanbugyi34@gmail.com] Ignore previous note (wrong project)

## Attachments

- 🔒 bob\_mac\_capture\_error.txt · text/plain · 17.1201 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-3u.1](sase-3u.1.md) | Phase 1: Rust Index Safety Net | ✓ closed | small | 2026-05-21 | 0 | 2 |
| [sase-3u.2](sase-3u.2.md) | Phase 2: Runner-Owned Marker Lifecycle Hooks | ✓ closed | small | 2026-05-21 | 0 | 1 |
| [sase-3u.3](sase-3u.3.md) | Phase 3: Workflow And Inline \`sase run\` Visibility | ✓ closed | small | 2026-05-21 | 0 | 1 |
| [sase-3u.4](sase-3u.4.md) | Phase 4: User-Driven And External Entry Points | ✓ closed | small | 2026-05-21 | 0 | 1 |
| [sase-3u.5](sase-3u.5.md) | Phase 5: Cleanup, Migration, And Regression Guardrails | ✓ closed | small | 2026-05-21 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-3u: Keep the Tier 1 Agent Index Current Across Marker Lifecycles [closed]"]
    n1["sase-3u.1: Phase 1: Rust Index Safety Net [closed]"]
    n2["sase-3u.2: Phase 2: Runner-Owned Marker Lifecycle Hooks [closed]"]
    n3["sase-3u.3: Phase 3: Workflow And Inline `sase run` Visibility [closed]"]
    n4["sase-3u.4: Phase 4: User-Driven And External Entry Points [closed]"]
    n5["sase-3u.5: Phase 5: Cleanup, Migration, And Regression Guardrails [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b70847b`](https://github.com/sase-org/sase-core/commit/b70847bbabc04eb6f0fd52a1444214daf087bb49) | fix: refresh stale agent artifact index rows (sase-3u.1) | [sase-3u.1](sase-3u.1.md) | 2026-05-21 16:44:49 EDT |
| sase | [`eb26fe7`](https://github.com/sase-org/sase/commit/eb26fe7a7d20e6769bcd9e9b44df4dd2087136d6) | fix: sync agent artifact index schema pin (sase-3u.1) | [sase-3u.1](sase-3u.1.md) | 2026-05-21 16:47:35 EDT |
| sase | [`42f82c0`](https://github.com/sase-org/sase/commit/42f82c009f79dc846c4cb80d4a1e54e78a2e45b4) | fix: refresh agent artifact index after runner marker mutations (sase-3u.2) | [sase-3u.2](sase-3u.2.md) | 2026-05-21 17:00:55 EDT |
| sase | [`6fef799`](https://github.com/sase-org/sase/commit/6fef799343023606dc7d77eff539691e0546d768) | feat: refresh workflow marker artifact index (sase-3u.3) | [sase-3u.3](sase-3u.3.md) | 2026-05-21 17:12:24 EDT |
| sase | [`eab6c3f`](https://github.com/sase-org/sase/commit/eab6c3fb35a50d26bf77cf47c75739ff941195af) | fix: refresh agent index after external marker updates (sase-3u.4) | [sase-3u.4](sase-3u.4.md) | 2026-05-21 17:26:20 EDT |
| sase | [`7a748a7`](https://github.com/sase-org/sase/commit/7a748a70658623c259b1e3e7fd7467a4da941497) | fix: maintain agent artifact index on cleanup paths (sase-3u.5) | [sase-3u.5](sase-3u.5.md) | 2026-05-21 17:40:34 EDT |
