# Bead: sase-1y2 — A +tag inside a swarm body is not inherited by a nested swarm

[Bead Pages](../README.md) / sase-1y2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:52:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xv][1] | Same function and symptom, different input |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xv/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1xx.3 note #2 (epic sase-1xx); confirmed by the land agent on 370040eb26. It predates the epic.

When a swarm body segment is `+bob-cli #pair` and `#pair` is also a swarm, only the first agent of `#pair` gets bob-cli. Cause: `leading_vcs_ref_text` and `prepend_inherited_vcs_ref` only recognize `#<workflow>:<ref>`, and swarm bodies are not passed through tag expansion. `%{+a | +b}` and side-by-side tags in a body do work, because those are rewritten to `#` refs first.

Likely fix: expand single tags in each segment where `_expand_macro_swarms_with_metadata` already rewrites side-by-side tags.

---

\## Bug

- **Location:** `src/sase/agent/_macro_swarm_parsing.py leading_vcs_ref_text / prepend_inherited_vcs_ref`

Macros: pair = `one\n---\ntwo`, outer = `+bob-cli #pair\n---\nlast`. Planning `#outer` gives `+bob-cli one`, `#git:home two`, `#git:home last`; the second should be in bob-cli.

Any library swarm that nests another swarm under a `+tag`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y2: A +tag inside a swarm body is not inherited by a nested swarm [ready]"]
```
