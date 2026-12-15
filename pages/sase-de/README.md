# Bead: sase-de — Fix pyscripts closer-dir false positive for clan-context test

[Bead Pages](../README.md) / sase-de

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rc](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rc/README.md) · **Assignee:** `sase-de`
**Created:** 2026-08-01 10:11:03 EDT · **Closed:** 2026-08-01 10:58:30 EDT

## Description

Repository-wide just check fails at lint (pyscripts): tools/pyscripts-260619 reports '[Rule 2] Closer dir: tools/sase_bead is referenced by tests/ace/tui/widgets/test_agent_display_clan_context_hints.py, but tests/ace/tui/tools/ exists'. The failing source and test were untouched while retuning model-alias defaults. Reproduce with just check or just _lint-pyscripts; adjust the test helper/import layout or pyscripts rule so the valid tools/sase_bead reference passes without weakening unrelated checks.

## Notes

[2026-08-01T14:16:21Z · bbugyi200.athena.rc] Fix the pyscripts script in my chezmoi repo and then re-vendor it into this repo using pyvendor. Use your /sase_plan skill to plan this all out first.

## Lineage

```mermaid
flowchart TD
    n0["sase-de: Fix pyscripts closer-dir false positive for clan-context test [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-de](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-de.md) | [sase-de](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`93dfb63`](https://github.com/sase-org/sase/commit/93dfb63587ece702ffde02b752cfd293da7eb2d8) | fix: update vendored pyscripts validator | [sase-de](README.md) | 2026-08-01 10:55:59 EDT |
