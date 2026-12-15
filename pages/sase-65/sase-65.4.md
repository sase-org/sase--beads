# Bead: sase-65.4 — CI lane hardening, regen tooling polish, and contributor docs

[Bead Pages](../README.md) / [sase-65](README.md) / sase-65.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-65.4`
**Created:** 2026-07-15 18:03:04 EDT
**Plan:** [202607/visual\_snapshot\_determinism.md](https://github.com/sase-org/sase--plans/blob/main/202607/visual_snapshot_determinism.md)

## Description

Phase `guardrails-and-docs` in approved epic plan `sase/repos/plans/202607/visual_snapshot_determinism.md`.

## Notes

[2026-07-16T01:05:01Z · bryanbugyi34@gmail.com] COMMIT: a376d6386

[2026-07-30T21:54:31Z · bryanbugyi34@gmail.com] [2026-07-16T01:02:09Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented CI visual-lane hardening via SASE_PYTEST_EXCLUDE_VISUAL for Python 3.13/3.14, with unit coverage for true/false selection; documented exact pinned rendering, Linux-only regeneration, intentional renderer upgrades, macOS investigation overrides, CI artifacts, and authoritative CI lanes. Verification: 18 selector tests passed; full visual suite 214 passed, 1 skipped; non-visual coverage lane 17220 passed, 7 skipped at 78.42%; Markdown, Ruff, YAML, pyscripts, toobig, SASE validation, and committed-plan validation passed. Repository-wide just check remains blocked by four pre-existing mypy errors in unchanged src files; independent Symvision also reports two unchanged private-import violations.

## Dependencies

- **Depends on:** [sase-65.3](sase-65.3.md) ✓ · ⧖ 2026-07-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-65.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-65.4/README.md) | [sase-65.4](sase-65.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`9b29ec4`](https://github.com/sase-org/sase/commit/9b29ec4115f08107100597d9473c2dfd33bf18e4) | ci: harden visual snapshot lanes (sase-65.4) | [sase-65.4](sase-65.4.md) | 2026-07-15 21:05:13 EDT |
