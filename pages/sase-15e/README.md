# Bead: sase-15e — sase-core flake: sudo\_runner post\_spawn\_identity\_failure\_reaps\_barred\_worker parses an empty worker.pid

[Bead Pages](../README.md) / sase-15e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-157.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-157.land.md) · **Size:** small
**Created:** 2026-09-21 12:25:14 EDT · **Closed:** 2026-10-26 13:58:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15f][1] | Sibling sudo_runner parallel-load flake reported in the same sase-157.9 note; fixes touch the same test module |
| related | [bead:sase-15h][2] | Adjacent sudo_runner test flake under parallel load in the same tests/ fixture tree; a fixture-level fix could collide |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15f/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15h/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase sase-157.9 (sase-core macOS portability epic) as a PROPOSED FOLLOW-UP; filed by the sase-157 land agent. Not caused by sase-157: the racy pattern is byte-identical at the epic's base commit (`60782f2^`, then `crates/sase_gateway/src/sudo_runner.rs:3232` and `:4297-4298`).

Repo: sase-core. Test: `crates/sase_gateway/src/sudo_runner/tests/worker.rs` `post_spawn_identity_failure_reaps_barred_worker` (~line 401). The same pattern exists in `post_spawn_publish_failure_reaps_barred_worker` (~line 442) and one other worker.pid read site in the same test module.

Observation (sase-157.9 note, 2026-09-21): panicked once with `ParseIntError { kind: Empty }` across repeated Linux `just check` runs under parallel load, and passed on rerun.

Root cause: `waiting_worker_script()` in `crates/sase_gateway/src/sudo_runner/tests/support.rs` records its pid with `printf '%s\n' "$$" > "$detach_dir/worker.pid"`. The shell opens and truncates the file before `printf` writes. The runner, on the forced identity/publish failure, reaps (kills) the barred worker. If the kill lands between the open and the write, `worker.pid` stays empty forever. The test then does `fs::read_to_string(...worker.pid)` and `pid.trim().parse::<u32>().unwrap()`, which panics on the empty string.

Fix (test-only): treat an empty `worker.pid` as "the worker never recorded its pid" in every read site (skip the liveness assertion, as the existing `if let Ok(...)` already does for a missing file), and/or have the stub write the pid atomically (`printf ... > "$f.tmp" && mv "$f.tmp" "$f"`). Keep the `!process_alive(pid)` assertion for the non-empty case. Verify with repeated `./scripts/check.sh test -p sase_gateway sudo_runner` runs under load.

The sase-core macOS CI leg is now required (sase-157.9), so this flake can turn master red on either platform.

---

\## Flake report

- **Test:** `crates/sase_gateway/src/sudo_runner/tests/worker.rs::post_spawn_identity_failure_reaps_barred_worker`
- **Repro:** `./scripts/check.sh test -p sase_gateway sudo_runner`

1 failure (`ParseIntError { kind: Empty }` unwrap) across repeated Linux `just check` runs under full parallel load; passed on rerun of the unchanged tree. Not reproduced serially. Root cause identified by code reading (SIGKILL between shell redirection truncate and printf). Reported by sase-157.9.

## Notes

[2026-10-05T16:52:44Z · 0wy] Implemented the bead's atomic-publish half in sase-core (waiting_worker_script now writes worker.pid via tmp+rename before the argv record, and the argv record itself via tmp+rename; reader requires a complete BEGIN/END frame and polls with the existing 10s deadline). Local evidence on master 16095fcf: 7 new argv_record regressions pass, both cli launcher tests pass with new executor-success assertions, 20x launcher stress green, full sudo_runner suite 53/53, 20x post_spawn stress green, and full sase-core check exit 0. Not closing: fresh GitHub Actions confirmation on Ubuntu+macOS is still pending.

[2026-10-26T17:58:04Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-core c57b662c (10-05, after last +1 09-26) makes waiting_worker_script publish worker.pid via tmp+rename (crates/sase_gateway/src/sudo_runner/tests/support.rs:516-521), the bead's prescribed fix; no post_spawn failures in sase-core ToolRun groups since 09-26.

## +1 Evidence

> **+1** by `sase-17y.land` · 2026-09-24 15:19:43 EDT
> **Observed since:** 2026-09-24 14:01:45 EDT
>
> Independent reproduction relayed by the sase-17y land agent from phase sase-17y.1's PROPOSED FOLLOW-UP (2026-09-24): sase_gateway post_spawn_publish_failure_reaps_barred_worker hit the same empty worker.pid ParseIntError under full sase-core check load, and passed on rerun. The same racy printf-to-worker.pid pattern already named in this bead's scope.

> **+1** by `sase-1ah.land` · 2026-09-26 13:27:35 EDT
> **Observed since:** 2026-09-26 13:15:54 EDT
>
> Independent observation from sase-1ah.2 note #2: sase_gateway post_spawn_publish_failure_reaps_barred_worker failed in the full check lane and passed in isolation on the unchanged tree. This is the sibling worker.pid race already named in this task's scope; it interrupted E4 verification.

## Lineage

```mermaid
flowchart TD
    n0["sase-15e: sase-core flake: sudo_runner post_spawn_identity_failure_reaps_barred_worker parses an empty worker.pid [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2g.final.f0][1] | Flake bead statuses for P1 guardrails consolidation | 4 |
| read-by | [agent:sase-17y.land][2] | Candidate duplicate for 17y.1 proposed flake follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2g.final.f0/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17y.land/README.md

<!-- sase:referenced-by:end -->
