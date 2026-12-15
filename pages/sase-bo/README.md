# Bead: sase-bo — Align Spark model completion description casing

[Bead Pages](../README.md) / sase-bo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bo`
**Created:** 2026-07-31 08:43:10 EDT · **Closed:** 2026-07-31 09:55:45 EDT

## Description

Discovered in an unrelated full-suite verification run. tests/test_xprompt_model_completion.py::test_model_completion_catalog_reflects_real_builtin_model_metadata fails reproducibly in isolation: the current catalog description is 'codex (gpt53spark)' while the test expects 'Codex (gpt53spark)'. Decide the intended provider display casing and align the registry/catalog implementation and assertion.

## Notes

[2026-07-31T13:55:45Z · sase-bo] Implemented explicit human-facing provider display_name metadata while preserving lowercase routing identity, and made the model completion catalog prefer that display label with backward-compatible fallbacks. Verified 27 focused registry/completion tests pass, including Spark description Codex (gpt53spark); formatting, Ruff, mypy, pyscripts, changelog, toobig, SASE validation, and committed-plan validation pass; full tests passed 24,775 non-visual tests with 7 skips. just check remains blocked only by pre-existing Symvision failure tracked in ready bead sase-c3, and 53 recurring unrelated visual baseline mismatches are tracked in ready bead sase-c6.

[2026-07-31T13:56:27Z · sase-bo] Follow-up triage: sase-c3 was canceled as a duplicate of canonical in-progress bead sase-c1, which tracks the same pre-existing Symvision failure.

[2026-07-31T13:57:34Z · sase-bo] Finalizer verification confirmed the bead is closed; 27 focused registry/completion tests passed, all 24,775 non-visual tests passed, and only independently tracked pre-existing Symvision and visual snapshot failures blocked the full check.

## Lineage

```mermaid
flowchart TD
    n0["sase-bo: Align Spark model completion description casing [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bo](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bo/README.md) | [sase-bo](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9562e53`](https://github.com/sase-org/sase/commit/9562e53663e551795eadbc48a8873f8040286614) | fix: preserve provider display names in model completions | [sase-bo](README.md) | 2026-07-31 09:58:32 EDT |
