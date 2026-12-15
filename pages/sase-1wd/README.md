# Bead: sase-1wd — Capacity inspector: show each row's model

[Bead Pages](../README.md) / sase-1wd

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1iy](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iy.md) · **Assignee:** `sase-1wd.land`
**Created:** 2026-12-02 07:08:44 EST · **Closed:** 2026-12-02 12:28:13 EST
**Plan:** [202612/capacity\_row\_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capacity_row_models.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md

<!-- sase:links:end -->

## Description

Every concrete agent row in the TUI capacity inspector, `sase agent load` (table and `-j`), the inspector's `y` copy, and the cap-chip tooltip shows the agent's recorded launch model, or its non-LLM role. Effort appears only when the provider honours it, unknown models read as unknown, and monitors and gates never show an inherited model. The feature adds no new I/O and changes nothing in sase-core.

## Notes

[2026-12-02T15:35:37Z · sase-1wd.land] FOLLOW-UP TRIAGE (all proposals from sase-1wd.4): note #1 accepted as new medium bug task sase-1wf, now ready, after a real isolated fallback-switch reproduction retained opus/claude/xhigh while setting the agy override. Searches across statuses and the last-week all-task sweep found no semantic duplicate; inspected active sase-n4.5/.2 and sase-1tc/.2 and found adjacent attribution/host-error guards, not causal ownership of the March fallback metadata omission. This remains explicitly outside this epic per its plan. Note #2 declined as a new task: exact-node warmup GC flake is already sase-1v2; appended the proposing bead and ToolRun 8fb9702e9391b9623b5031a2c2522ff0 there. No +1 because the phase triage already identified that owner and this lander did not independently reproduce the flake. Neither proposal blocks this landing.

[2026-12-02T15:37:55Z · sase-1wd.land] LANDING AUDIT at 9c3ca52d9b: read the epic (no original notes or DECISIONS choices), all four closed children and every note, approved plan:202612/capacity_row_models.md, governing rust-core-required/size-alias-effort-ladder/project-labels-never-keys decisions, all five epic commits, and current report/view/provider/CLI/TUI code. Fresh origin/master fetch equals HEAD; 65e1d742a0^..HEAD contains only this epic commits, so there is no post-start outside change to integrate. Verified additive report JSON and y-copy serializer, suppressed monitor/gate identities, shared formatters, role classification, model collision/planned rows, column sizing, theme rebuild, and five committed inspector goldens. 106 focused tests passed in 6.64s. Closed promised fixed bugs sase-1wa and sase-1w9; sase-1wb was already closed. epic-symbols reports none. Parent link is absent. NOT READY TO CLOSE: (1) CLI queued/attention/rider non-LLM rows omit both model and role, and TUI queued/rider/member detail headings omit the role; reproduced using real renderers with verify monitor/wait monitor/gate rows. (2) _model_facts pairs a running-marker agy/gemini-3.8-flash-high model with stale meta provider claude and retains xhigh; current fallback test codifies this mixed identity instead of the approved model/provider fallback pair. (3) registry failure is caught in report building but recorded_model_value_text calls provider_cli_status_color_map again on the render path and raises; reproduced 2 registry attempts during the builder and a third raising during agy detail rendering. These are epic work, not new tasks. A medium tale will fix these bounded gaps, add regressions, verify, then close this epic and mark its original plan done in the same coding turn.

[2026-12-02T17:28:13Z · sase-1wd.land--2] Landing verification passed: ToolRun bbf6beab79453b32f541215be3c574c0 (monitor gcg8zg0a9vqg) completed with exit 0 and verdict pass; all recorded check stages passed, including scoped tests. Standalone just symvision passed, and sase bead epic-symbols reported no entries. Visual verification: the updater report had no created, updated, skipped, or unstable captures; all five capacity-inspector goldens were unchanged. The Agents-tab check passed 14 tests with 16 unchanged goldens, including all three capacity goldens. Capacity-inspector checks passed in EST and TZ=UTC, with five unchanged goldens in each run.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1wd.1](sase-1wd.1.md) | Honoured-effort provider capability | ✓ closed | small | 2026-12-02 | 1 | 1 |
| [sase-1wd.2](sase-1wd.2.md) | Model identity in the capacity report and shared view | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [sase-1wd.3](sase-1wd.3.md) | Unified Model/Role column in the TUI capacity inspector | ✓ closed | medium | 2026-12-02 | 1 | 2 |
| [sase-1wd.4](sase-1wd.4.md) | Model column in sase agent load and the cap-chip tooltip | ✓ closed | small | 2026-12-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1wd: Capacity inspector: show each row's model [closed]"]
    n1["sase-1wd.1: Honoured-effort provider capability [closed]"]
    n2["sase-1wd.2: Model identity in the capacity report and shared view [closed]"]
    n3["sase-1wd.3: Unified Model/Role column in the TUI capacity inspector [closed]"]
    n4["sase-1wd.4: Model column in sase agent load and the cap-chip tooltip [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wd.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.1/README.md) | [sase-1wd.1](sase-1wd.1.md) | 1 |
| [bbugyi200.athena.sase-1wd.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.2/README.md) | [sase-1wd.2](sase-1wd.2.md) | 1 |
| [bbugyi200.athena.sase-1wd.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.3.md) | [sase-1wd.3](sase-1wd.3.md) | 2 |
| [bbugyi200.athena.sase-1wd.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.4/README.md) | [sase-1wd.4](sase-1wd.4.md) | 1 |
| [bbugyi200.athena.sase-1wd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md) | [sase-1wd](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`65e1d74`](https://github.com/sase-org/sase/commit/65e1d742a0be7586ae32e1102c9289e409675d2c) | feat(llm-provider): report honoured reasoning effort | [sase-1wd.1](sase-1wd.1.md) | 2026-12-02 08:50:56 EST |
| sase | [`41e7c79`](https://github.com/sase-org/sase/commit/41e7c79091a3b79022232e94c0ea2bd443136480) | feat(capacity): flow model identity from records to capacity view rows | [sase-1wd.2](sase-1wd.2.md) | 2026-12-02 09:30:36 EST |
| sase | [`2ce260f`](https://github.com/sase-org/sase/commit/2ce260f14da5b3d6c3f434394b54deb6359d8d45) | feat(capacity): add model role column to inspector | [sase-1wd.3](sase-1wd.3.md) | 2026-12-02 10:02:45 EST |
| sase | [`7e1664d`](https://github.com/sase-org/sase/commit/7e1664dd682432726e5d5369978d1a29efb902c1) | feat(agents): show recorded model in sase agent load and cap-chip tooltip | [sase-1wd.4](sase-1wd.4.md) | 2026-12-02 10:17:24 EST |
| sase | [`9c3ca52`](https://github.com/sase-org/sase/commit/9c3ca52d9bcc0da3b8f6e101b8a7f782ab3ead78) | feat(ace): complete capacity inspector Model/Role layout | [sase-1wd.3](sase-1wd.3.md) | 2026-12-02 10:26:23 EST |
| sase | [`ff65ce0`](https://github.com/sase-org/sase/commit/ff65ce0fbc233a215c4de023b1e2a02397a72c80) | fix(capacity): preserve role and provider identity | [sase-1wd](README.md) | 2026-12-02 11:00:00 EST |
| sase | [`2e04d87`](https://github.com/sase-org/sase/commit/2e04d8775a060e286ad53ba2cc7c66fcf1296db8) | fix(capacity): fail open on provider palette lookup errors | [sase-1wd](README.md) | 2026-12-02 12:14:55 EST |
| sase--plans | [`sase--plans@09f7482`](https://github.com/sase-org/sase--plans/commit/09f7482595fb83bcf08dda80c397d3d62c24f314) | docs(plans): mark capacity row models plan done | [sase-1wd](README.md) | 2026-12-02 12:30:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wd.1][1] | Need the epic's governing decisions and design context for its assigned phase | 1 |
| read-by | [agent:sase-1wd.2][2] | need epic decisions and context | 2 |
| read-by | [agent:sase-1wd.4][3] | Need epic DECISIONS that bind this phase | 1 |
| read-by | [agent:sase-1wd.land--1][4] | Re-read the landing epic, descendants, evidence notes, and linked plan before closing it | 1 |
| read-by | [agent:sase-1wd.land--2][4] | Confirm the epic and its descendants are eligible for verified closeout after the passing full gate | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wd.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md

<!-- sase:referenced-by:end -->
