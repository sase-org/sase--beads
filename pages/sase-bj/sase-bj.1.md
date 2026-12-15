# Bead: sase-bj.1 — Conventional-subject grammar in the Rust core

[Bead Pages](../README.md) / [sase-bj](README.md) / sase-bj.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bj.1` · **Size:** medium
**Created:** 2026-07-31 07:14:09 EDT · **Closed:** 2026-07-31 07:21:45 EDT
**Plan:** [202607/conventional\_commit\_subject\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202607/conventional_commit_subject_gate.md)

## Description

core_grammar: add a pure `commit_subject` domain module to sase-core that parses a commit subject into type/scope/breaking/description, classifies exemptions, and reports a stable violation code; expose it through the `sase_core_py` binding.

## Notes

[2026-07-31T11:28:58Z · sase-bj.1] Landed sase-core commit d8cb1e2 on origin/master. Verified cargo fmt --all -- --check, cargo clippy --workspace --all-targets -- -D warnings, cargo test --workspace, Rust grammar cases, and the PyO3 binding round trip.

[2026-07-31T11:29:10Z · sase-bj.1] PROPOSED FOLLOW-UP: Cache agent-name registry state during bead association publication — the post-commit publication step repeatedly rescanned dismissed bundles per association record while holding the bead-store write lock, consuming high CPU for nearly seven minutes until stopped after durable commit and bead state were complete.

## Dependencies

- **Blocks:** [sase-bj.2](sase-bj.2.md) ✓ · ⧖ 2026-07-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bj.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bj.1/README.md) | [sase-bj.1](sase-bj.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d8cb1e2`](https://github.com/sase-org/sase-core/commit/d8cb1e2d116b994d04749fd3904c084b7e250f8b) | feat(commit): parse conventional commit subjects | [sase-bj.1](sase-bj.1.md) | 2026-07-31 07:22:24 EDT |
