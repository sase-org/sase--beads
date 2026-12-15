# Bead: sase-10i — sase-core stitch landed unformatted code on master; fmt gate only went red post-push

[Bead Pages](../README.md) / sase-10i

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.x` · **Size:** large
**Created:** 2026-09-13 20:58:50 EDT · **Closed:** 2026-09-22 12:03:38 EDT

## Description

sase-core master accepted a commit that fails the repo's own fmt gate, and downstream
agent workspaces inherited the red gate.

Commit 3fa0a542e67bf838d78e4102f6c72d810f35facd ("fix(continuation): decouple retention
run cap from MAX_NODES via new MAX_RETENTION_RUNS constant", SASE_TYPE=stitch,
SASE_AGENT=bbugyi200.athena.ar, authored 2026-09-13 17:56 EDT) landed on
gh:sase-org/sase-core master with test code in
crates/sase_core/src/continuation/retention.rs that fails `./scripts/check.sh fmt-check`
(single-line `run(...)` calls that rustfmt rewraps). sase-core CI (ci.yml) runs
`check.sh fmt-check` on master pushes, so the push turned master CI red *after* landing
— nothing blocked it: the athena stitch flow evidently pushed without local
`just check` passing (or its rustfmt disagreed with the pinned toolchain), and post-push
CI redness does not stop a landing.

Observed impact: ~1.5h later, monitor 89dp49ttb35n (lane sase-xe.16.11.7.15.3 on
apollo) ran `just check` in a fresh sase-core clone at that master and failed in 7s on
the inherited fmt diffs — a gate failure the phase worker did not cause (its own dirty
files never touched retention.rs). The breakage was fixed in passing by d0ec62c
("feat(fleet): publish remote renderer parity fields", 2026-09-14 00:11 UTC), so master
is green again; the remaining work is the gap itself.

Investigate and close the gap:
1. Reconstruct how the athena agent's stitch landed without fmt passing (athena-side
   verification skipped? rustfmt/toolchain drift vs rust-toolchain.toml? stitch hook
   ordering?).
2. Decide and implement the guard: e.g. sase-core stitch hooks must run
   `./scripts/check.sh fmt-check` (cheap, seconds) before push, or the landing flow
   must respect per-SHA CI status before declaring success.
3. Verify a deliberately unformatted stitch attempt is refused or surfaced loudly.

---

\## Bug

- **Location:** `gh:sase-org/sase-core stitch/landing verification (scripts/check.sh fmt-check); commit 3fa0a54`

git checkout 3fa0a54 in a sase-core clone and run ./scripts/check.sh fmt-check (or just check): rustfmt diffs in crates/sase_core/src/continuation/retention.rs, exit 1

Every downstream agent workspace pulling sase-core master inherits a failing just check gate; broke monitor 89dp49ttb35n's fleet-wire-parity gate run on apollo and cascaded into a degraded follow-up launch

## Notes

[2026-09-14T01:00:28Z · x] Related (link write blocked): bead:sase-xv is an adjacent sase-core just check lane defect touching the same verification entry point (scripts/check.sh). 'sase artifact link add' currently fails: plans hidden clone has uncommitted or untracked changes (see companion task on that failure).

## Lineage

```mermaid
flowchart TD
    n0["sase-10i: sase-core stitch landed unformatted code on master; fmt gate only went red post-push [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5g.grk][1] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1pu.5.1.5.1][2] | Check whether the existing core formatting task covers this clean-base failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pu.5.1.5.1/README.md

<!-- sase:referenced-by:end -->
