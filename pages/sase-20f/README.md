# Bead: sase-20f — Filter dotted nested fields (decisions.\<id\>.\*) in \_minimal\_plan\_example

[Bead Pages](../README.md) / sase-20f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-208.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-208.land/README.md) · **Size:** small
**Created:** 2026-12-18 19:51:36 EST

## Description

\## Bug

- **Location:** `src/sase/main/plan_validate_render.py:113-128 (_minimal_plan_example)`

Run:
\```bash
.venv/bin/python -c 'from sase.sdd.plan_validate import plan_frontmatter_schema, validate_plan; from sase.main.plan_validate_render import _minimal_plan_example; ex = _minimal_plan_example(plan_frontmatter_schema("legend")); r = validate_plan(ex, "legend"); print(r.ok, [(d.code, d.message) for d in r.diagnostics])'
\```
(Reproduces identically on tale, epic, and legend schemas.)

Root cause: `src/sase/main/plan_validate_render.py:113-128` (`_minimal_plan_example`) only filters `"[]" not in field.name`, omitting a `"." not in field.name` filter for dotted nested map subfields (`decisions.<id>.ask` and `decisions.<id>.default`), so they get emitted as top-level YAML keys rejected with `unknown-key`.


Every failed human `sase plan validate` run prints a minimal valid example containing `decisions.<id>.ask` and `decisions.<id>.default` as top-level YAML keys, which fails validation with `unknown-key` if copied by a human or agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-20f: Filter dotted nested fields (decisions.&lt;id&gt;.*) in _minimal_plan_example [open]"]
```
