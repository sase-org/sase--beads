# Bead: sase-z3 — Replace star model shortcuts with equals shortcuts

[Bead Pages](../README.md) / sase-z3

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0i4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0i4.md) · **Assignee:** `sase-z3.land`
**Created:** 2026-09-09 19:46:28 EDT
**Plan:** [202609/equals\_model\_shortcuts.md](https://github.com/sase-org/sase--plans/blob/main/202609/equals_model_shortcuts.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/equals_model_shortcuts.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/equals_model_shortcuts.md

<!-- sase:links:end -->

## Description

ACE and xprompt-aware external editors use =alias and ==model for model completion while retiring the former star syntax and preserving their shared completion contract

## Notes

[2026-10-05T14:09:57Z · sase-1eq.land] DISCOVERED ISSUE (sase-1eq.land, 2026-10-05; relays sase-1eq.9 PROPOSED FOLLOW-UP #1): sase-nvim tests/lsp_model_shortcut_smoke.lua still asserts the retired star trigger. Against sase-macro-lsp 0.36.5 built from sase-core fe2ef0e6, it fails with "`*` is not advertised as a completion trigger character" because the advertised trigger set now includes "=" and not "*". It later asserts "*la" alias completion. This epic's star-to-equals migration moved the server to "=alias" and "==model", so the smoke belongs to the sase-z3.3 cross-repo verification. Repro from the sase-nvim checkout: SASE_MACRO_LSP_CMD=<venv>/bin/sase-macro-lsp nvim --headless -u NONE -c 'set rtp+=.' -c "lua print(pcall(dofile,'tests/lsp_model_shortcut_smoke.lua'))" -c 'qa!'. The other smokes from that proposal (project_tag highlight, artifact_ref, vcs_ref) now pass; vcs_project fails separately and is filed as its own task.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-z3.1](sase-z3.1.md) | Migrate the shared core and LSP shortcut grammar | ✓ closed | medium | 2026-09-09 | 1 | 1 |
| [sase-z3.2](sase-z3.2.md) | Adopt equals shortcuts throughout ACE | ✓ closed | medium | 2026-09-09 | 1 | 1 |
| [sase-z3.3](sase-z3.3.md) | Verify the cross-repository migration | ◐ in_progress | small | 2026-09-09 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-z3: Replace star model shortcuts with equals shortcuts [in_progress]"]
    n1["sase-z3.1: Migrate the shared core and LSP shortcut grammar [closed]"]
    n2["sase-z3.2: Adopt equals shortcuts throughout ACE [closed]"]
    n3["sase-z3.3: Verify the cross-repository migration [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-z3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z3.1/README.md) | [sase-z3.1](sase-z3.1.md) | 1 |
| [bbugyi200.athena.sase-z3.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z3.2/README.md) | [sase-z3.2](sase-z3.2.md) | 1 |
| [bbugyi200.athena.sase-z3.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z3.3/README.md) | [sase-z3.3](sase-z3.3.md) | 0 |
| [bbugyi200.athena.sase-z3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-z3.land/README.md) | [sase-z3](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@c86d66e`](https://github.com/sase-org/sase-core/commit/c86d66e99b006579bab2f95cbb5819c9f6e103ab) | feat(editor)!: use equals model shortcuts | [sase-z3.1](sase-z3.1.md) | 2026-09-09 20:16:35 EDT |
| sase | [`0dc3536`](https://github.com/sase-org/sase/commit/0dc3536782a38da976262be332cc603a0e915b3f) | feat(ace): adopt equals model shortcuts | [sase-z3.2](sase-z3.2.md) | 2026-09-09 21:38:17 EDT |
