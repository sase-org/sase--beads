# Bead: sase-5j — Plan: Separate SDD Repository - Provider-Level Opt-In for VCS Workflows

[Bead Pages](../README.md) / sase-5j

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-07 23:23:34 EDT · **Closed:** 2026-07-08 02:54:14 EDT
**Plan:** [202607/sdd\_separate\_repo.md](https://github.com/sase-org/sase--plans/blob/main/202607/sdd_separate_repo.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/sdd_separate_repo.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/sdd_separate_repo.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-5j.1](sase-5j.1.md) | Phase 1 - Storage policy model, config, and call-site conversion (pure equivalence) | ✓ closed | small | 2026-07-07 | 1 | 1 |
| [sase-5j.2](sase-5j.2.md) | Phase 2 - Materialization framework and SDD push plumbing (inert until a provider opts in) | ✓ closed | small | 2026-07-07 | 1 | 1 |
| [sase-5j.3](sase-5j.3.md) | Phase 3 - GitHub provider opt-in (sase-github, plus small sase-side integration) | ✓ closed | small | 2026-07-07 | 1 | 1 |
| [sase-5j.4](sase-5j.4.md) | Phase 4 - Migration and creation tooling, doctor coverage | ✓ closed | small | 2026-07-07 | 1 | 1 |
| [sase-5j.5](sase-5j.5.md) | Phase 5 - Agent-facing path discovery and documentation | ✓ closed | small | 2026-07-07 | 1 | 1 |
| [sase-5j.6](sase-5j.6.md) | Phase 6 - Store-aware consumers: plan search, TUI watchers, prompt export | ✓ closed | small | 2026-07-07 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-5j: Plan: Separate SDD Repository - Provider-Level Opt-In for VCS Workflows [closed]"]
    n1["sase-5j.1: Phase 1 - Storage policy model, config, and call-site conversion (pure equivalence) [closed]"]
    n2["sase-5j.2: Phase 2 - Materialization framework and SDD push plumbing (inert until a provider opts in) [closed]"]
    n3["sase-5j.3: Phase 3 - GitHub provider opt-in (sase-github, plus small sase-side integration) [closed]"]
    n4["sase-5j.4: Phase 4 - Migration and creation tooling, doctor coverage [closed]"]
    n5["sase-5j.5: Phase 5 - Agent-facing path discovery and documentation [closed]"]
    n6["sase-5j.6: Phase 6 - Store-aware consumers: plan search, TUI watchers, prompt export [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n5
    n1 -.-> n6
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5j](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-5j.md) | [sase-5j](README.md) | 0 |
| [bbugyi200.athena.sase-5j.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.1/README.md) | [sase-5j.1](sase-5j.1.md) | 1 |
| [bbugyi200.athena.sase-5j.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.2/README.md) | [sase-5j.2](sase-5j.2.md) | 1 |
| [bbugyi200.athena.sase-5j.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.3/README.md) | [sase-5j.3](sase-5j.3.md) | 1 |
| [bbugyi200.athena.sase-5j.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.4/README.md) | [sase-5j.4](sase-5j.4.md) | 1 |
| [bbugyi200.athena.sase-5j.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.5/README.md) | [sase-5j.5](sase-5j.5.md) | 1 |
| [bbugyi200.athena.sase-5j.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5j.6/README.md) | [sase-5j.6](sase-5j.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4637a8a`](https://github.com/sase-org/sase/commit/4637a8aa15539c4955eb696fb9a83d1c4362013a) | refactor(sdd): introduce storage policy resolver (sase-5j.1) | [sase-5j.1](sase-5j.1.md) | 2026-07-07 23:55:25 EDT |
| sase | [`8cf369d`](https://github.com/sase-org/sase/commit/8cf369de2c9826176129371691796445f0d7ab0c) | feat(sdd): use resolved SDD store in consumers (sase-5j.6) | [sase-5j.6](sase-5j.6.md) | 2026-07-08 00:14:45 EDT |
| sase | [`d105287`](https://github.com/sase-org/sase/commit/d1052879babb499661ae4fd9873974cbcb44e5c2) | feat(sdd): add provider SDD materialization plumbing (sase-5j.2) | [sase-5j.2](sase-5j.2.md) | 2026-07-08 00:17:34 EDT |
| sase | [`ee106e0`](https://github.com/sase-org/sase/commit/ee106e0b398465119898e01836584d95f709c7a7) | feat: add SDD path discovery for agents (sase-5j.5) | [sase-5j.5](sase-5j.5.md) | 2026-07-08 00:23:25 EDT |
| sase | [`5568489`](https://github.com/sase-org/sase/commit/556848902da6b636b3c46e55cc6377852350f894) | feat: add SDD companion repo config (sase-5j.3) | [sase-5j.3](sase-5j.3.md) | 2026-07-08 00:37:11 EDT |
| sase | [`9ea3c7b`](https://github.com/sase-org/sase/commit/9ea3c7b983ce28c1ffc357e19369b03fc7b3ec4f) | feat: add SDD separate-repo migration tooling (sase-5j.4) | [sase-5j.4](sase-5j.4.md) | 2026-07-08 01:07:07 EDT |
