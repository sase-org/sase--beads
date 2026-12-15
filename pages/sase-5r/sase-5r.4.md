# Bead: sase-5r.4 — Phase 4 — Migrate sase to the published package

[Bead Pages](../README.md) / [sase-5r](README.md) / sase-5r.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5r.4`
**Created:** 2026-07-11 20:04:47 EDT
**Plan:** [202607/toolong\_extraction.md](https://github.com/sase-org/sase--plans/blob/main/202607/toolong_extraction.md)

## Description

Repository/worktree requirement: perform all work for this bead in ~/projects/github/bbugyi200/toolong/. This directory is the existing local git repository whose remote points to bbugyi200/toolong; use it directly and do not create or use another checkout.

## Notes

[2026-07-12T21:27:57Z · bryanbugyi34@gmail.com] SASE now installs toobig>=0.1.0,<0.2.0 from PyPI and uses the toobig binary/Just target/xprompt integration. just install and just toobig pass; all 16,733 tests pass. just check passes formatting and every lint stage including lint (toobig), then stops at unrelated pre-existing init-memory drift that cannot be changed without explicit user approval.

[2026-07-30T21:46:46Z · bryanbugyi34@gmail.com] [2026-07-12T20:35:59Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Phase 4 migration implemented in the sase workspace; focused tests pass (15 passed). Blocked on sase-5r.3: just install cannot resolve bbugyi-toolong because PyPI trusted publishing failed with invalid-publisher (pending publisher not configured). Retained lib/bugyi-260221.sh because protected provider shims still reference it.

[2026-07-30T21:47:08Z · bryanbugyi34@gmail.com] [2026-07-12T20:39:09Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Phase 4 migration implemented in the sase workspace; focused migration tests pass (15 passed). Still blocked on sase-5r.3 as of 2026-07-12: PyPI returns 404 for bbugyi-toolong, the latest publish workflow run 29207782700 failed, and both just install and just check fail because bbugyi-toolong>=0.1.0,<0.2.0 cannot be resolved. Retained lib/bugyi-260221.sh because protected provider shims still reference it.

## Dependencies

- **Depends on:** [sase-5r.3](sase-5r.3.md) ✓ · ⧖ 2026-07-11
