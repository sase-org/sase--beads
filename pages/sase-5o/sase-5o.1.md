# Bead: sase-5o.1 — Phase 1 — The \`fakey\` CLI and scenario engine

[Bead Pages](../README.md) / [sase-5o](README.md) / sase-5o.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5o.1`
**Created:** 2026-07-10 17:01:51 EDT
**Plan:** [202607/fakey\_provider.md](https://github.com/sase-org/sase--plans/blob/main/202607/fakey_provider.md)

## Notes

[2026-07-10T21:28:41Z · bryanbugyi34@gmail.com] COMMIT: ad3e1eba2

[2026-07-30T21:45:26Z · bryanbugyi34@gmail.com] [2026-07-10T21:24:39Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented standalone fakey CLI/scenario engine, persistent attempt state and invocation records, bundled scenarios, console script, barriers/timeouts, streaming/usage, failure markers, SIGTERM handling, and 24 focused tests. Verification: installed CLI smoke passed; tests/fakey 24 passed; full suite 16200 passed, 7 skipped. just check passes fmt/ruff/mypy/pyscripts and is blocked only by pre-existing unrelated pyvision warning for ChangeSpecProjectFile in src/sase/ace/changespec/discovery.py.

## Dependencies

- **Blocks:** [sase-5o.3](sase-5o.3.md) ✓ · ⧖ 2026-07-10

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5o.1/README.md) | [sase-5o.1](sase-5o.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad3e1eb`](https://github.com/sase-org/sase/commit/ad3e1eba20969489ebd368118019f76209fb6e5e) | feat(fakey): add deterministic scenario CLI (sase-5o.1) | [sase-5o.1](sase-5o.1.md) | 2026-07-10 17:28:27 EDT |
