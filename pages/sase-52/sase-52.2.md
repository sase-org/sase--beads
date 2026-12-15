# Bead: sase-52.2 — Phase 2: Python Fan-Out Integration

[Bead Pages](../README.md) / [sase-52](README.md) / sase-52.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-52.2`
**Created:** 2026-06-20 14:29:30 EDT · **Closed:** 2026-06-20 15:21:53 EDT
**Plan:** [202606/alt\_brace\_syntax.md](https://github.com/sase-org/sase--plans/blob/main/202606/alt_brace_syntax.md)

## Description

Repo: sase workspace 10. Depends on Phase 1 and a rebuilt editable Rust extension (just rust-install). Wire new core grammar through Python wrappers: update src/sase/xprompt/_directive_alt.py (docstrings, _ALT_DIRECTIVE_RE/has_alt_directive() detect %{, alt-inner-region handles brace spans). Update tests in test_directives_split_alternatives.py and test_directives_has_helpers.py; keep %(...) compatibility tests. Update launch-path comments. Validation: just install (if needed); just rust-install; pytest tests/test_directives_split_alternatives.py tests/test_directives_has_helpers.py.

## Dependencies

- **Depends on:** [sase-52.1](sase-52.1.md) ✓ · ⧖ 2026-06-20
- **Blocks:** [sase-52.7](sase-52.7.md) ✓ · ⧖ 2026-06-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-52.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-52.2/README.md) | [sase-52.2](sase-52.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2cb2239`](https://github.com/sase-org/sase/commit/2cb2239e4018902d9b4c5ba2921f011ccec2c371) | feat(xprompt): wire %{...} brace alt shorthand through Python fan-out (sase-52.2) | [sase-52.2](sase-52.2.md) | 2026-06-20 15:24:01 EDT |
