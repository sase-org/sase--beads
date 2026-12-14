# Bead: sase-1xx.1 — Name fan-out agents by project

[Bead Pages](../README.md) / [sase-1xx](README.md) / sase-1xx.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6l.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6l.plan.md) · **Assignee:** `sase-1xx.1` · **Size:** small
**Created:** 2026-12-13 19:18:36 EST · **Closed:** 2026-12-13 19:40:49 EST
**Plan:** [202612/multi\_project\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202612/multi_project_tags.md)

## Description

names: name agents from a project alternation by project (audit.bob_cli, audit.sase) instead of by number, composing with the model suffix and falling back to numbers on a clash.

## Notes

[2026-12-14T00:40:49Z · sase-1xx.1] Fan-out children of a project alternation are now named by project: %id:audit %{+bob-cli | +sase} gives audit.bob_cli and audit.sase, composing with model suffixes in source order. Named branches keep their names; a branch that sets both project and model keeps the model suffix; a Patch, an unknown ref, or a suffix clash keeps numbers for the whole group. For phase axis: reuse project_fanout_suffixes(prompts) in src/sase/macro/_directive_alt_project.py; it returns one suffix per prompt and the caller checks for clashes. Verified with 27 new tests in tests/test_directives_split_projects_naming.py and a passing sase tool run check (504fe6d5d0182639f90e3c8655863920). Docs updated in directive-composition.md.

## Dependencies

- **Blocks:** [sase-1xx.3](sase-1xx.3.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xx.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.1/README.md) | [sase-1xx.1](sase-1xx.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cbbcdae`](https://github.com/sase-org/sase/commit/cbbcdae59a5a7d5e5856f97aff743c9baff36ebe) | feat(macro): name project fan-out agents by project | [sase-1xx.1](sase-1xx.1.md) | 2026-12-13 19:42:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xx.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1xx.3][2] | Predecessor phase notes | 1 |
| read-by | [agent:sase-1xx.6][3] | Prior phase notes inform counts work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xx.6/README.md

<!-- sase:referenced-by:end -->
