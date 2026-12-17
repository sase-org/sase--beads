# Bead: sase-1zz.1 — Abandon unrecoverable sealed candidates in sase-core's release steward policy

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.1` · **Size:** medium
**Created:** 2026-12-17 16:41:34 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

steward-core-fix: update sase-core's release_steward::policy::handle_active_train so an unpublishable sealed candidate with zero PyPI files and a completed release.yml run whose retained assets are missing or workflow is broken at tag proposes abandon_candidate instead of wedging in Waiting forever, with Rust unit tests.

## Dependencies

- **Blocks:** [sase-1zz.3](sase-1zz.3.md) ◐ · ⧖ 2026-12-17
