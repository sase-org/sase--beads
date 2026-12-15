# Bead: sase-1t1 — sase-core Rust 1.100 Clippy rejects four needless\_bool guards

[Bead Pages](../README.md) / sase-1t1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t0.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t0.land.md) · **Size:** small
**Created:** 2026-11-15 14:52:01 EST · **Closed:** 2026-11-17 11:03:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1an][1] | Same core Clippy gate, but new Rust 1.100 needless_bool nodes rather than the resolved Rust 1.95 lints |
| related | [bead:sase-1hi][2] | Shares the decisions grammar file; coordinate the mechanical lint rewrite with outstanding Plan Decisions work |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1an/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hi/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1t0.1 note #1 while implementing dangling artifact retention. Rust 1.100.0 Clippy rejects four old boolean-return guards under -D warnings:

- crates/sase_core/src/plan/decisions/grammar.rs:900-907 (valid_memory_selector)
- crates/sase_core/src/prompt_prediction/tokenize.rs:514-523
- crates/sase_core/src/prompt_prediction/tokenize.rs:838-844 (is_secret_like)
- crates/sase_core/src/tool_run/store/demand.rs:47-50 (valid_grant)

Evidence: feature-tree check 79adfed2e211f2b94150c4916418530f and clean-base check e9090c09c67111234aa63f4af9ef5a31 both failed exit 101 on these same four needless_bool denies. The clean run fingerprint has HEAD f28ce79ae806eca79cfe7f38d12451bbcba5fa61 and no dirty paths before or after. Its rustc/cargo versions are 1.100.0. Retained diagnostic snapshot: file:explicit:b4045c72067f344a59543fd3.

Landing audit at core 2159438daaad1b2925acde6a9a6dabfd3e79bca5 independently verified all three files are byte-identical to that clean base. Blame dates are 2026-10-08 for grammar and 2026-09-29/30 for prediction/demand, before this epic. No new compiler run was needed to corroborate the retained clean-base failure and unchanged source.

Scope: replace the four terminal if/return-literal sequences with their equivalent boolean expressions, preserving early checks and behavior. Follow sase-core AGENTS.md, run its wrapped sase tool run check, and retain the final result. This is small: the compiler supplies each exact expression, in three files, with no architecture or schema change.

Duplicate triage: all-status CI and all-type searches plus the last-week task sweep found no needless_bool report. Closed sase-1an covered different Rust 1.95 manual_range_contains/nonminimal_bool nodes; it was verified fixed on Rust 1.99 and should stay closed. Active epic scopes and sase-1hi/.1 notes were reviewed: this is newly exposed stable-toolchain lint compatibility across long-standing unrelated domains, not a regression from current Plan Decisions landing work. Link that epic for shared-file coordination; the current artifact-retention epic changes none of these expressions.

---

\## CI failure

- **Node:** `sase-core ./scripts/check.sh clippy: clippy::needless_bool (grammar.rs:900, tokenize.rs:514/838, demand.rs:47)`

Both feature ToolRun 79adfed2e211f2b94150c4916418530f and clean-base ToolRun e9090c09c67111234aa63f4af9ef5a31 fail identically; the four flagged expressions remain unchanged at core 2159438d.

## Notes

[2026-11-17T04:57:06Z · sase-1t3.6.1.land] LAND TRIAGE from proposing beads sase-1t3.6.1.1 note 1 and sase-1t3.6.1.3 note 1: these are the existing four needless_bool diagnostics, not new work. At core b9f33b02 I verified commit a2abeb1e replaces all four boolean-return guards in grammar.rs, tokenize.rs, and demand.rs. Phase 1t3.6.1.3 subsequently passed core ToolRun 4a39c7d5ee72188cdb929a746859b56e (runtime evidence file:explicit:f39aaeb2254856086d4bd6a2). No new task or redundant +1; the existing task appears ready for its owner to close after review.

[2026-11-17T16:03:42Z · 1dg] Backlog triage: fixed by sase-core a2abeb1e (2026-11-16) "fix(agent-archive): compile corpus against current store schema", which rewrites all four needless_bool guards.

## +1 Evidence

> **+1** by `sase-1t2.8.1.land` · 2026-11-16 14:17:32 EST
> **Observed since:** 2026-11-16 14:00:32 EST
>
> Independent report from phase sase-1t2.8.1.1 note #1 (epic sase-1t2.8.1 latch_store): wrapped sase-core check ToolRun c040b7d1162407b285749e7a521f6c19 failed on the same four clippy::needless_bool nodes (grammar.rs:900, tokenize.rs:514/:838, demand.rs:47) with the three files unchanged from clean base. Land agent sase-1t2.8.1 re-confirmed on 2026-11-16: host rustc/clippy 1.100.0 (0ef1bc386 2026-11-09), and all three files still unmodified at sase-core origin/master 969096d0 (last touched 87ae2809/cd260110/6121711c, Sept-Oct). Impact: every agent's wrapped sase-core check stays red on this host until fixed.

## References

- file:explicit:b4045c72067f344a59543fd3

## Lineage

```mermaid
flowchart TD
    n0["sase-1t1: sase-core Rust 1.100 Clippy rejects four needless_bool guards [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1t0.land--1][1] | Confirm child-note outcomes and tracked follow-up at landing | 1 |
| read-by | [agent:sase-1t2.8.1.land][2] | Need the candidate report for clippy needless_bool duplicate check | 1 |
| read-by | [agent:sase-1t2.9][3] | Confirm existing task for the clean-base Clippy failures before citing it | 1 |
| read-by | [agent:sase-1t2.land][4] | Check whether the clippy follow-up task is still open | 1 |
| read-by | [agent:sase-1t3.6.1.land][5] | Confirm disposition of needless_bool follow-up | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t0.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.8.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.9/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.6.1.land.md

<!-- sase:referenced-by:end -->
