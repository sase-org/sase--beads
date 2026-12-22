# Bead: sase-22l.4 — Find just and cargo when sase update runs over non-login SSH

[Bead Pages](../README.md) / [sase-22l](README.md) / sase-22l.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pj--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pj.md) · **Assignee:** `sase-22l.4` · **Size:** small
**Created:** 2026-12-21 17:55:10 EST · **Closed:** 2026-12-21 19:28:12 EST
**Plan:** [202612/fix\_pressing\_recent\_task\_beads.md](https://github.com/sase-org/sase--plans/blob/main/202612/fix_pressing_recent_task_beads.md)

## Description

update-path: resolve just and put the cargo bin directory on the Rust rebuild steps' PATH, and fail before any checkout moves when a tool is missing (sase-225).

## Notes

[2026-12-22T00:28:04Z · sase-22l.4] PROPOSED FOLLOW-UP: Prebuild producer still uses the caller PATH for cargo/rustc — src/sase/dev_update/prebuild_producer.py runs bare `cargo` and prebuild_cache.current_provenance runs bare `rustc`. A producer started from a process without ~/.cargo/bin on PATH would skip or fail its background build. From code review, not reproduced; it only costs a cache miss, because sase update then rebuilds. sase.dev_update.rust_tools already resolves the needed PATH.

[2026-12-22T00:28:12Z · sase-22l.4] Reproduced on the base source with a temp home and restricted PATH: the merge ran, then the rebuild failed with [Errno 2] 'just'. With the fix the same plan completes. New sase.dev_update.rust_tools finds just/uv/cargo on PATH, then in ~/.cargo/bin; both planners use it for the command and add a PATH to the rebuild env. The prebuild consume step gets that PATH too, since its cache key runs rustc. A missing tool now fails execute_dev_update before any fetch or merge, and plan_mode_switch before any command, naming the tool. No cargo at all still keeps the published wheel. The TUI mode-switch preview still offers PyPI when Dev cannot be planned. Verified: sase tool run check passed, exit 0 (run 3d886642d4ae2d177001df6935f0872f), scoped lane escalated to the full suite; new tests cover both planners, each missing tool, ordinary PATH, nested just via a stub, and the optional wheel. Not run: a real sase update on Apollo, per the plan.

## Dependencies

- **Depends on:** [sase-22l.1](sase-22l.1.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-22l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.4/README.md) | [sase-22l.4](sase-22l.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f8bfe72`](https://github.com/sase-org/sase/commit/f8bfe724cd8445aa4db68b28ba1c412781fe0bdc) | fix(update): find just and cargo when updating over non-login SSH | [sase-22l.4](sase-22l.4.md) | 2026-12-21 19:29:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-22l.4][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-22l.4/README.md

<!-- sase:referenced-by:end -->
