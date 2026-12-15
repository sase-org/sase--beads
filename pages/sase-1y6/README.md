# Bead: sase-1y6 — Replacing a model ignores a %{%m:opus \| %m:sonnet} group and writes a second %m

[Bead Pages](../README.md) / sase-1y6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:56:51 EST

## Description

Proposed by sase-1xx.4 note #2 (epic sase-1xx). Old behavior, pinned by the sase-core test `alternation_branches_are_never_targets`. The Add mode from that epic already recognizes such a group and extends it, so Replace could use the same detection and replace the whole group when its branches hold only models.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/editor/model_alias_shortcut.rs`

Accept `=large` with Ctrl+F in `%{%m:opus | %m:sonnet} Use =la`. The result is `%{%m:opus | %m:sonnet} Use %m:@large`.

Anyone replacing the model in a prompt that fans out over whole `%m` directives.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y6: Replacing a model ignores a %{%m:opus | %m:sonnet} group and writes a second %m [ready]"]
```
