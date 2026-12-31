# Bead: sase-29f.1.1 — Cache parsed name sources in sase-core

[Bead Pages](../README.md) / [sase-29f.1](sase-29f.1.md) / sase-29f.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.1` · **Size:** medium
**Created:** 2026-12-30 20:23:33 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

## Description

sources: add the cached scan of artifacts and dismissed bundles, its source change checks, binding and tests in sase-core.

## Notes

[2026-12-31T05:59:08Z · sase-29f.1.1] PROPOSED FOLLOW-UP: sase-1vv timing flake recurred — sase-core check bb16ae647b46648d7d180be39256afd3 failed only agent_scan::index::tests::query_cache::identical_revalidate_is_cheaper_than_cold_decode (40 decodes cold in 30.58 ms, zero warm in 44.26 ms). Unchanged isolated rerun passed (18.78 ms cold, 4.38 ms warm). No index or timing assertion changes.

## Dependencies

- **Blocks:** [sase-29f.1.3](sase-29f.1.3.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.1/README.md) | [sase-29f.1.1](sase-29f.1.1.md) | 0 |
