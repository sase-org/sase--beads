# Bead: sase-zg — Retire agents\_unified\_query

[Bead Pages](../README.md) / sase-zg

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_unified_query`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zf.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zf.2/README.md) · **Size:** small
**Created:** 2026-09-10 19:08:13 EDT · **Closed:** 2026-10-10 08:03:17 EDT

## Flag

- **Key:** `agents_unified_query`
- **Remove by date:** `2026-12-09`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-zj][1] | The agents_unified_query flag bead owns eventual legacy-branch deletion; the picker must stay flag-aware until sase-zg retires the flag. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zj/README.md

<!-- sase:links:end -->

## Description

The Agents tab parses, evaluates, and edits its filter with the shared agents-live boolean query profile through the Rust corpus engine and the FilterBar chrome.

---

\## Feature flag `agents_unified_query` · sunset

- **On:** The Agents tab parses, evaluates, and edits its filter with the shared agents-live boolean query profile through the Rust corpus engine and the FilterBar chrome.
- **Off:** The Agents tab keeps the legacy agent_query dialect, the QueryEditModal editor, and the pure-Python evaluator.

**Remove when:** The unified dialect has shipped as the default for a full release with no rollback need, and the legacy agent_query package has no remaining production callers.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T12:03:17Z · sase-1jc.6] Epic sase-1jc authorizes retiring agents_unified_query (all 23 flags resolved enabled; user requested clean slate superseding dossier wait dates). Phase sase-1jc.6 removed the registry definition, made the Rust agents-live profile and FilterBar unconditional, deleted the legacy agent_query parser/evaluator/pushdown, QueryEditModal and Off branches after tracing every consumer, and kept saved-query legacy-dialect warning compatibility, history scoping via live keys, Rust pushdown, and async refresh. Verified: just fmt clean; focused suites green (query persistence, unified filter, pushdown, loader window, finalize plan/fleet, seed, machines, node jump/finder, refresh paths, kill/dismiss, completion, filter-bar, tiering oracle, timezone, macro directives, query conformance).

## Lineage

```mermaid
flowchart TD
    n0["sase-zg: Retire agents_unified_query [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.12][1] | Audit dossier closure for clean-slate ledger | 1 |
| read-by | [agent:sase-1jc.6][2] | Need dossier scope for agents_unified_query retirement in phase sase-1jc.6 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.6/README.md

<!-- sase:referenced-by:end -->
