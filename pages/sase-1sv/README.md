# Bead: sase-1sv — Replace stale Gemini 3.7 Flash pins in reads macro and SASE examples

[Bead Pages](../README.md) / sase-1sv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ss.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ss.land/README.md) · **Size:** small
**Created:** 2026-11-13 20:24:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1l4][1] | Operational stale pins are separate from catalog membership policy; coordinate supported replacement choices. |
| related | [bead:sase-1sw][2] | Two independently deployable halves of sase-1ss.1 note 4: home selectors and shipped SASE selectors. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sw/README.md

<!-- sase:links:end -->

## Description

Proposing bead: sase-1ss.1, PROPOSED FOLLOW-UP note #4 (SASE half). Confirmed on cf7a09f15b: sase/macros/reads.md:45 explicitly invokes agy/gemini-3.7-flash-high and tests/test_macro_swarm_local_helpers.py:111 pins it. docs/reference/macros/directive-syntax.md:34, config examples, src/sase/default_config.yml:355 and src/sase/config/sase.schema.json:4013 carry the same obsolete model. Current agy 1.5.8 models omits every 3.7 Flash variant, and the accepted research documents its invalid-model launch error. Update operational pins and current examples to an accessible fixed-effort slug, using gemini-3.8-flash-high for the conservative equivalent unless the example intentionally demonstrates Hydrogen. Update the matching macro assertion; regenerate config docs through the normal renderer. Do not remove historical changelog text or catalogued Enterprise-only rows in this task: catalog policy belongs to sase-1l4. Read macros/docs memory before edits, then just fix and sase tool run check. The separate chezmoi task handles home snippets and tmux. Small because the root cause is a finite set of literal pins with no backend behavior change.

---

\## Bug

- **Location:** `sase/macros/reads.md:45; tests/test_macro_swarm_local_helpers.py:111; src/sase/default_config.yml:355; src/sase/config/sase.schema.json:4013; docs examples`

Compare agy models on 1.5.8 with rg -n gemini-3.7-flash-high sase/macros/reads.md tests/test_macro_swarm_local_helpers.py docs/reference/macros/directive-syntax.md src/sase/default_config.yml src/sase/config/sase.schema.json. Explicit macro pins still select a missing model despite repaired provider tiers.

The reads helper and copied examples fail to launch agy on non-Enterprise accounts.

## References

- file:explicit:f2c9f2cf6efe4975f5e36cbb

## Lineage

```mermaid
flowchart TD
    n0["sase-1sv: Replace stale Gemini 3.7 Flash pins in reads macro and SASE examples [ready]"]
```
