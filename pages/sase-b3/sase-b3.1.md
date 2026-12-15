# Bead: sase-b3.1 — Canonical fuzzy matcher in sase-core

[Bead Pages](../README.md) / [sase-b3](README.md) / sase-b3.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-b3.1` · **Size:** medium
**Created:** 2026-07-30 04:18:16 EDT · **Closed:** 2026-07-30 04:27:53 EDT
**Plan:** [202607/fuzzy\_artifact\_ref\_completion.md](https://github.com/sase-org/sase--plans/blob/main/202607/fuzzy_artifact_ref_completion.md)

## Description

fuzzy: add the shared tier/score/runs fuzzy matcher and its ordering comparator to crates/sase_core/src/editor/fuzzy.rs, with the three-pass alignment that makes highlights land on the segment the user meant.

## Notes

[2026-07-30T08:29:14Z · sase-b3.1] Verified cargo fmt --all -- --check, cargo clippy --workspace --all-targets -- -D warnings, and cargo test --workspace; published sase-core commit 36f1d29.

## Dependencies

- **Blocks:** [sase-b3.3](sase-b3.3.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-b3.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-b3.1/README.md) | [sase-b3.1](sase-b3.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@36f1d29`](https://github.com/sase-org/sase-core/commit/36f1d29d19b98174e2d0df4e525e67baacecc788) | feat(editor): add canonical fuzzy matcher | [sase-b3.1](sase-b3.1.md) | 2026-07-30 04:28:09 EDT |
