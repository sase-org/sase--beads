# Bead: sase-eh — Build historical bead ID re-prefix migration

[Bead Pages](../README.md) / sase-eh

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sf](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sf.md) · **Assignee:** `sase-eh` · **Size:** large
**Created:** 2026-08-03 04:30:31 EDT · **Closed:** 2026-08-03 17:40:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ys][1] | Superseded general re-prefix migration; its close reason prefers a one-off hand migration for a single leaked-prefix store |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ys/README.md

<!-- sase:links:end -->

## Description

Approved plan plans:202608/bead_prefix_mint_guard.md identified pre-fix stores such as bob-cli whose issue_prefix leaked the ProjectSpec key gh_bobs-org__bob-cli. The mint guard only forward-repairs future top-level beads; existing key-prefixed IDs remain in event streams, bead_id frontmatter in sidecar plans, design refs, ChangeSpecs, agent names, chat transcripts, and commit history. Scope: design and implement a safe historical bead ID re-prefix migration, including a rename primitive in sase-core, cross-repo reference rewrites, dry-run/audit output, rollback or recovery semantics, and tests proving mixed-prefix stores migrate without losing lineage.

## Notes

[2026-08-03T21:40:10Z · sase-ez.land] Verified at close: bob-cli bead store config.json is {issue_prefix: bob-cli, next_counter: 15} with five renamed event streams and thirteen closed issues under the new IDs; the leaked-prefix token audit is clean across the bob-cli beads sidecar, plans sidecar, agents sidecar, and ~/.sase/agent_name_registry.json.

## +1 Evidence

> **+1** by `sp` · 2026-08-03 08:59:37 EDT
>
> Independent reproduction during unrelated coder-alias verification on 2026-08-03: full just check failed the core-binding exposure test because bead_prefix_migration_apply, bead_prefix_migration_preview, bead_rewrite_id_tokens, and bead_validate_issue_prefix are collected from source but absent from sase_core_rs. The same focused rerun kept bead shorthand canonicalization tests failing because shorthand IDs such as 1/1.1 were not resolved. This corroborates the active historical re-prefix primitive work.

## References

- [plan:202608/bead\_prefix\_mint\_guard.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_prefix_mint_guard.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-eh: Build historical bead ID re-prefix migration [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-eh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-eh/README.md) | [sase-eh](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ms--code][1] | Candidate related report: historical bead ID re-prefix migration | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ms.md

<!-- sase:referenced-by:end -->
