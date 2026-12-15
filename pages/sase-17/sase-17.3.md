# Bead: sase-17.3 — Phase 2C: Pure-Rust Evaluation Engine and Batch API

[Bead Pages](../README.md) / [sase-17](README.md) / sase-17.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-17.3`
**Created:** 2026-04-29 02:53:30 EDT · **Closed:** 2026-04-29 03:27:45 EDT
**Plan:** [202604/rust\_backend\_phase2\_query.md](https://github.com/sase-org/sase--plans/blob/main/202604/rust_backend_phase2_query.md)

## Description

Evaluate compiled queries against ChangeSpecWire lists in Rust with Python-equivalent semantics. Add searchable text extraction, status stripping (workspace suffixes, legacy READY TO MAIL), error suffix detection, running-agent/process markers, and status/project/name/sibling/recursive-ancestor matching. Build a Rust QueryEvaluationContext (name map, status map, lowercase cache, ancestor memo) and batch APIs compile_query and evaluate_query_many. Substring matching only (no regex). Parity tests vs Python golden corpus.

## Dependencies

- **Depends on:** [sase-17.1](sase-17.1.md) ✓ · ⧖ 2026-04-29
- **Depends on:** [sase-17.2](sase-17.2.md) ✓ · ⧖ 2026-04-29
- **Blocks:** [sase-17.4](sase-17.4.md) ✓ · ⧖ 2026-04-29

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6b0adb4`](https://github.com/sase-org/sase-core/commit/6b0adb4c2367aa9052a830fa4746d1e1aab91671) | feat(query): Phase 2C pure-Rust query evaluator and batch API (sase-17.3) | [sase-17.3](sase-17.3.md) | 2026-04-29 03:27:33 EDT |
| sase | [`cbfbd14`](https://github.com/sase-org/sase/commit/cbfbd14e5f3228c46b76d004525be476371fddcb) | chore: close sase-17.3 (Phase 2C done in sase-core) (sase-17.3) | [sase-17.3](sase-17.3.md) | 2026-04-29 03:28:01 EDT |
