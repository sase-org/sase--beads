# Bead: sase-15f — sase-core flake: sudo\_runner cwd\_removed\_after\_authentication\_fails\_before\_dispatch\_and\_cleans\_up leaves the cwd behind under load

[Bead Pages](../README.md) / sase-15f

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-157.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-157.land.md) · **Size:** large
**Created:** 2026-09-21 12:26:09 EDT · **Closed:** 2026-10-30 04:43:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15e][1] | Sibling sudo_runner parallel-load flake reported in the same sase-157.9 note; fixes touch the same test module |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15e/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-157.9 (sase-core macOS portability epic) as a PROPOSED FOLLOW-UP; filed by the sase-157 land agent. Not attributed to sase-157: the test body and its Fixture flow predate the epic (on Linux the Fixture already took the detached path before sase-157.4 made it explicit), and the failure has not been reproduced.

Repo: sase-core. Test: `crates/sase_gateway/src/sudo_runner/tests/dispatch.rs` `cwd_removed_after_authentication_fails_before_dispatch_and_cleans_up` (~line 348).

Observation (sase-157.9 note, 2026-09-21): failed once on the `assert!(!cwd.exists())` assertion across repeated Linux `just check` runs under parallel load, and passed on rerun.

The test writes a `remove_cwd_on_probe` marker so the stub sudo removes the manifest cwd during the authentication probe, then expects a RunnerError, a removed cwd, a Skipped ledger entry, and sudo calls `-k, -v, -n -v, -k`. A surviving cwd suggests the stub's removal step did not run, ran against a different path form, or raced with the runner. The root cause is not yet known: reproduce under load first and capture the ledger/calls when the assertion fails.

The sase-core macOS CI leg is now required (sase-157.9), so this flake can turn master red on either platform.

---

\## Flake report

- **Test:** `crates/sase_gateway/src/sudo_runner/tests/dispatch.rs::cwd_removed_after_authentication_fails_before_dispatch_and_cleans_up`
- **Repro:** `./scripts/check.sh test -p sase_gateway sudo_runner`

1 failure (`!cwd.exists()` assertion) across repeated Linux `just check` runs under full parallel load; passed on rerun of the unchanged tree. Not reproduced serially; ledger and sudo-call trace were not captured. Reported by sase-157.9.

## Notes

[2026-10-30T08:43:00Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 336 recorded core check runs and all 40 core failure-signature groups; 12 recent core CI runs green, with the exact node passing Linux and macOS in 41003095905. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-15f: sase-core flake: sudo_runner cwd_removed_after_authentication_fails_before_dispatch_and_cleans_up leaves the cwd behind under load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2g.final.f0][1] | Flake corroboration counts and 17m rename epic state for P1 sequencing | 4 |
| read-by | [agent:research.5g.grk][2] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md

<!-- sase:referenced-by:end -->
