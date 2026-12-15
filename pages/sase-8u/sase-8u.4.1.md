# Bead: sase-8u.4.1 — Restore core release readiness

[Bead Pages](../README.md) / [sase-8u.4](sase-8u.4.md) / sase-8u.4.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `athena.sase-8u.4.1` · **Size:** medium
**Created:** 2026-07-23 09:53:07 EDT · **Closed:** 2026-07-23 10:10:12 EDT
**Plan:** [202607/finish\_capitalized\_snippet\_aliases.md](https://github.com/sase-org/sase--plans/blob/main/202607/finish_capitalized_snippet_aliases.md)

## Description

'Restore core release readiness' section: fix the current gateway Clippy failure, preserve the snippet implementation, and verify the release-plz release containing the new binding.

## Notes

[2026-07-23T14:10:43Z · bryanbugyi34@gmail.com] COMMIT: 7d55028

[2026-07-30T22:13:17Z · bryanbugyi34@gmail.com] [2026-07-23T14:07:38Z · bryanbugyi34@gmail.com] (restored 2026-07-30) 2026-07-23 implementation evidence: linked sase-core was refreshed at origin/master f6f6a83. ApiError now boxes only its ApiErrorWire payload in crates/sase_gateway/src/routes.rs; IntoResponse unwraps the box into the same JSON wire object. No snippet files, versions, pins, changelogs, tags, or lint suppressions changed. PASS cargo test -p sase_gateway (85 library/binary tests); PASS focused composer, explicit-collision, alias-reference, native metadata, PyO3 plain-dict, and Rust LSP fallback tests; PASS just rust-check (fmt check, workspace Clippy with -D warnings, full workspace tests) on rustc 1.97.0. Release evidence is pending: the validated fix remains local and is not yet in origin/master; release-plz PR #27 remains open/unstable at 8520140 with its prior cargo fmt + clippy + test failure; latest tag and PyPI sase-core-rs version remain v0.8.0/0.8.0. Keep this phase in_progress until an upstream release commit containing f6f6a83 plus the gateway fix is green and its exact published wheel passes the required compose_snippet_catalog smoke test.

## Dependencies

- **Blocks:** [sase-8u.4.2](sase-8u.4.2.md) ✓ · ⧖ 2026-07-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8u.4.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8u.4.1.md) | [sase-8u.4.1](sase-8u.4.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@7d55028`](https://github.com/sase-org/sase-core/commit/7d5502869608043de3e0441d1b204bc0e3acf5d7) | fix(gateway): box API error wire payload (sase-8u.4.1) | [sase-8u.4.1](sase-8u.4.1.md) | 2026-07-23 10:10:43 EDT |
