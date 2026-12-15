# Bead: sase-sk — Replace toobig\_split revision dedupe with conditional admission

[Bead Pages](../README.md) / sase-sk

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0c1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0c1.md) · **Assignee:** `sase-sk.land`
**Created:** 2026-08-23 16:21:05 EDT
**Plan:** [202608/toobig\_split\_conditional\_admission.md](https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_conditional_admission.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/toobig_split_conditional_admission.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:c061ba0b35bc68781b2fd78b | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/toobig_split_conditional_admission.md

<!-- sase:links:end -->

## Description

AXE retries oversized-file maintenance without repository-HEAD dedupe keys, and each queued toobig_split proposal uses durable %if admission to allocate no agent or workspace unless its target file is still at least 700 lines long.

## Notes

[2026-08-25T17:01:47Z · sase-tk.land] DISCOVERED ISSUE: corroborated during sase-tk landing from PROPOSED FOLLOW-UP on phase sase-tk.3 (same release/version gap already proposed by sase-sk.2). bugyi-chops master still pins sase>=0.16.0,<0.17.0 while tests import sase.feature_flags and typed-admission surfaces absent from the published 0.16.0 wheel; the README dev-checkout workaround is documented, but the plan's requirement to publish against the first compatible SASE series remains unresolved. Current bugyi-chops tip 436c619 (sase-tk.3) passes only when BUGYI_CHOPS_VENV_BIN targets the current SASE source checkout. Handle this in sase-sk's release/version integration; no duplicate standalone task created.

[2026-10-20T12:43:39Z · toobig-89.test_github_actions_ci_workflow.0--1] DISCOVERED ISSUE: During unrelated GitHub Actions workflow-test split verification at HEAD 3cb4c57ca3,  failed on tests/test_release_watch_health.py at 1,253 lines (the test-file hard limit is 1,000); 0 confirms 1,253, and the primary checkout is clean. This file is outside the split diff and the failure is pre-existing and deterministic. It is above the 700-line toobig_split admission floor, so route its split through the toobig_split maintenance flow rather than opening a separate task bead.

[2026-10-28T15:47:02Z · toobig-8q.statistics_pane_helpers.0] DISCOVERED ISSUE: During the Statistics pane helper split verification at HEAD bb9115b4e0dc82d9853281c5b9d6e2ac542fa030 on 2026-10-28, just _lint-toobig deterministically reports tests/workspace_provider/test_reset_replay.py at 1,079 lines against the 1,000-line hard limit. The path is unchanged in this workspace, so the failure is unrelated to the current split. It is above the toobig_split 700-line admission floor and should go through this maintenance flow rather than a standalone task. Snapshot: file:explicit:c061ba0b35bc68781b2fd78b.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-sk.1](sase-sk.1.md) | Durable typed admission for AXE chop proposals | ✓ closed | medium | 2026-08-23 | 1 | 1 |
| [sase-sk.2](sase-sk.2.md) | Admission-gate toobig\_split at the configured line floor | ✓ closed | medium | 2026-08-23 | 0 | 0 |
| [sase-sk.3](sase-sk.3.md) | Remove revision-key guidance and roll out the guarded chop | ✓ closed | small | 2026-08-23 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-sk: Replace toobig_split revision dedupe with conditional admission [in_progress]"]
    n1["sase-sk.1: Durable typed admission for AXE chop proposals [closed]"]
    n2["sase-sk.2: Admission-gate toobig_split at the configured line floor [closed]"]
    n3["sase-sk.3: Remove revision-key guidance and roll out the guarded chop [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-sk.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sk.1/README.md) | [sase-sk.1](sase-sk.1.md) | 1 |
| [bbugyi200.athena.sase-sk.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sk.3/README.md) | [sase-sk.3](sase-sk.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`faed143`](https://github.com/sase-org/sase/commit/faed143237163b5618384fb60eb9bc16947a36bf) | feat(axe): route chop proposals through typed admission | [sase-sk.1](sase-sk.1.md) | 2026-08-23 17:24:39 EDT |
| sase | [`30e73cf`](https://github.com/sase-org/sase/commit/30e73cfbcaad6caca47d6c49ebd809b650c8a12e) | docs(axe): document typed-admission routing for chop proposals | [sase-sk.3](sase-sk.3.md) | 2026-08-23 18:11:15 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18j.10.land][1] | Need whether this epic owns splitting oversized files such as executor.py | 1 |
| read-by | [agent:toobig-8q.statistics_pane_helpers.0][2] | Assess whether the active toobig_split revision-dedupe epic owns this independent oversized test file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.10.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8q.statistics_pane_helpers.0/README.md

<!-- sase:referenced-by:end -->
