# Bead: sase-ei — Safely re-prefix historical bead identities

[Bead Pages](../README.md) / sase-ei

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-eh](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-eh/README.md) · **Assignee:** `sase-ei.land`
**Created:** 2026-08-03 04:47:53 EDT · **Closed:** 2026-08-03 15:41:23 EDT

## Description

Historical beads whose IDs leaked a ProjectSpec key can be migrated to the project's display-name prefix through a dry-run-first, restartable workflow that preserves lineage, rewrites owned references, and keeps old IDs and hosted URLs working as compatibility aliases without changing immutable commit history.

## Notes

[2026-08-03T12:59:10Z · sp] DISCOVERED ISSUE: During unrelated coder-alias verification on 2026-08-03, full just check failed tests/test_check_sase_core_rs_bindings_tool.py::test_dev_extension_exposes_every_collected_name because the dev extension lacks bead_prefix_migration_apply, bead_prefix_migration_preview, bead_rewrite_id_tokens, and bead_validate_issue_prefix. The same run also failed bead shorthand canonicalization tests; focused rerun kept the binding/shorthand failures reproducible while unrelated contention/UI failures passed. This appears causally linked to the active historical bead re-prefix migration primitives and blocks repository-wide just check.

[2026-08-03T19:41:23Z · sase-ez.3] Canceled by sase-ez.3 after removing retired plan files and bead-store alias residue.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ei.1](sase-ei.1.md) | Rust bead identity and alias primitive | ✓ closed | large | 2026-08-03 | 1 | 2 |
| [sase-ei.2](sase-ei.2.md) | Plan, ChangeSpec, and compatibility-page rewriters | ✓ closed | medium | 2026-08-03 | 1 | 1 |
| [sase-ei.3](sase-ei.3.md) | Historical agent identity and chat migration | ✓ closed | large | 2026-08-03 | 1 | 1 |
| [sase-ei.4](sase-ei.4.md) | Migration CLI and multi-store transaction | ✓ closed | large | 2026-08-03 | 1 | 0 |
| [sase-ei.5](sase-ei.5.md) | End-to-end verification and documentation | ✓ closed | medium | 2026-08-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ei: Safely re-prefix historical bead identities [closed]"]
    n1["sase-ei.1: Rust bead identity and alias primitive [closed]"]
    n2["sase-ei.2: Plan, ChangeSpec, and compatibility-page rewriters [closed]"]
    n3["sase-ei.3: Historical agent identity and chat migration [closed]"]
    n4["sase-ei.4: Migration CLI and multi-store transaction [closed]"]
    n5["sase-ei.5: End-to-end verification and documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ei.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ei.1.md) | [sase-ei.1](sase-ei.1.md) | 2 |
| [bbugyi200.athena.sase-ei.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ei.2/README.md) | [sase-ei.2](sase-ei.2.md) | 1 |
| [bbugyi200.athena.sase-ei.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ei.3.md) | [sase-ei.3](sase-ei.3.md) | 1 |
| [bbugyi200.athena.sase-ei.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ei.4.md) | [sase-ei.4](sase-ei.4.md) | 0 |
| [bbugyi200.athena.sase-ei.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ei.5/README.md) | [sase-ei.5](sase-ei.5.md) | 0 |
| [bbugyi200.athena.sase-ei.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ei.land/README.md) | [sase-ei](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0343b6f`](https://github.com/sase-org/sase-core/commit/0343b6f20a8210a631641d8764d8747037c24641) | feat(beads): add prefix migration primitives | [sase-ei.1](sase-ei.1.md) | 2026-08-03 07:56:36 EDT |
| sase | [`b763878`](https://github.com/sase-org/sase/commit/b763878d3dc938672722d6053737f8e706cdc180) | feat(beads): expose prefix migration facade | [sase-ei.1](sase-ei.1.md) | 2026-08-03 07:59:00 EDT |
| sase | [`f7e1fe2`](https://github.com/sase-org/sase/commit/f7e1fe2161e24e208869b1e8c64879ee3495ac94) | feat(beads): rewrite historical bead references | [sase-ei.2](sase-ei.2.md) | 2026-08-03 08:54:38 EDT |
| sase | [`b4db947`](https://github.com/sase-org/sase/commit/b4db947d2c746c1c4aebc68f3d3ecee95ae44a9f) | feat(agent-names): migrate historical agent identities | [sase-ei.3](sase-ei.3.md) | 2026-08-03 09:29:25 EDT |
