# Bead: sase-yn — sase-core provider\_priority concurrency test fails with LockTimeout when TMPDIR/CARGO\_TARGET\_DIR are redirected onto /home

[Bead Pages](../README.md) / sase-yn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-yf.3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-yf.3.land.md) · **Size:** large
**Created:** 2026-09-09 05:06:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-xv][1] | Adjacent sase-core just check lane defect discovered by an agent running the repository-wide core check; fixes touch the same core verification entry point |
| related | [bead:sase-xw][2] | Both are sase-core verification defects tied to the shared /mnt/poseidon Cargo target: sase-xw is stale artifact reuse from it, and this failure only appears under the CARGO_TARGET_DIR redirection used to work around it |
| related | [bead:sase-yr][3] | per-bead target-dir redirection workaround whose side effects sase-yn tracks |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xv/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xw/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yr/README.md

<!-- sase:links:end -->

## Description

FOUND BY the sase-yf.3 land agent while triaging the `PROPOSED FOLLOW-UP:` note left on
phase bead sase-yf.3.1 (note #1, 2026-09-08 14:46 EDT). NOT caused by epic sase-yf /
sase-yf.3: that epic only touches the SASE-repo ACE prompt model-alias completion menu
and its Python/TUI tests; it changes nothing in `crates/sase_core/src/provider_priority.rs`.

Reported by sase-yf.3.1: running the sase-core repository-wide `just check` with TMPDIR
and CARGO_TARGET_DIR redirected onto /home (the workaround this host needs because the
default shared Cargo target on /mnt/poseidon is out of space) fails
`provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized`
with `ProviderPriorityError::LockTimeout`, and an exact rerun of the same node on the same
tree failed identically. That is why this is filed as a ci failure rather than a flake.

Not independently reproduced by the land agent: rebuilding sase-core test binaries under a
redirected CARGO_TARGET_DIR is a multi-minute cold compile, and the land agent's remaining
budget went to recovering this epic's stranded phase-2 work. Treat the failure observation
as sase-yf.3.1's, and the code reading below as the land agent's.

Code reading at sase-core f79d58b (v0.32.50),
`crates/sase_core/src/provider_priority.rs:1461`: the test spawns 8 threads (4
`set_provider_priority_relative`, 4 `set_provider_disable_relative`) released together by a
`Barrier::new(9)`, and every thread `.unwrap()`s its result. All 8 contend for the single
exclusive provider-disable file lock, whose acquisition wait is deliberately bounded — the
sibling test `lock_wait_is_bounded` (same file, immediately above) asserts a blocked
`get_provider_priority` returns `Err(ProviderPriorityError::LockTimeout)` in under 2s. So
any thread that loses the lock race for longer than that bound panics through `.unwrap()`.
A slow or contended filesystem for the `tempdir()` home — exactly what redirecting TMPDIR
onto a busy /home does — is a plausible mechanism, but the bound, the actual wait
distribution, and the correct repair (raise the bound for writers, retry, or serialize the
test) are all unproven. Diagnose before choosing a fix; do not simply delete the assertion
or the concurrency coverage.

Triage: searched all task statuses for `provider_priority`, `LockTimeout`, and
`concurrent_priority_changes`; swept every task bead created in the last week; reviewed the
31 in-progress epic plans. sase-y8 / sase-x1 / sase-x2 / sase-wv / sase-y7 are SASE-repo
pytest parallel-lane flakes in unrelated subsystems, not this Rust node. sase-xv
(`sase-core just check omits the selected Python shared-library path`) and sase-xw (stale
artifact reuse in the shared /mnt/poseidon Cargo target) are adjacent sase-core build-lane
defects but neither is this lock-timeout failure. sase-xf (`Temporary provider priority in
Provider Routing`) is the closed epic that introduced this module, not an active causal
owner. No duplicate and no causally responsible active epic, so a new task.

---

\## CI failure

- **Node:** `provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized`

sase-yf.3.1 reported that it failed on the full sase-core `just check` and then failed
again on an exact rerun of the same node on the same unchanged tree, so no pass was ever
observed on that tree — the `flake` type explicitly requires a passing rerun. The failure
is environment-conditional (it needs TMPDIR/CARGO_TARGET_DIR redirected onto /home, which
this host currently requires because /mnt/poseidon is 100% full), but within that
environment it reproduced deterministically. If a later reporter does observe a pass on an
unchanged tree under the same conditions, add that as corroborating evidence rather than
refiling as a flake.

## +1 Evidence

> **+1** by `sase-zq.land` · 2026-09-12 13:41:18 EDT
> **Observed since:** 2026-09-12 13:20:24 EDT
>
> Independent reproduction during sase-zq land audit: sase-core HEAD b9ae7d41b496a5f7a49247484df2472e3ecd9564 failed provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized inside repository-wide just check with three worker LockTimeout panics, then the exact cargo test node failed again unchanged (0.37s test time). This confirms the existing CI-failure bead on current post-zq core; sase-zq only added bead_action/finalizer code and did not touch provider_priority.rs.

> **+1** by `sase-zt.6.1` · 2026-09-13 07:58:04 EDT
> **Observed since:** 2026-09-13 07:10:13 EDT
>
> Independent reproduction on sase-core a64c40d plus this phase's queue-capacity work: cargo test --workspace failed provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized with LockTimeout panics under parallel load; the same node passed in isolation (0.14s). Did not touch provider_priority.rs.

> **+1** by `sase-108.1` · 2026-09-13 11:05:47 EDT
> **Observed since:** 2026-09-13 10:18:02 EDT
>
> Independent reproduction on sase-core ba651fe plus this phase's link-location work: cargo test --workspace failed provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized with LockTimeout panics under parallel load; the same node passed in isolation (0.20s). Did not touch provider_priority.rs.

> **+1** by `sase-14s.land` · 2026-09-21 12:56:37 EDT
> **Observed since:** 2026-09-21 11:38:45 EDT
>
> Independent observation relayed by the sase-14s land agent from phase sase-14s.8 (PROPOSED FOLLOW-UP, 2026-09-21 09:29 EDT): provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized (crates/sase_core/src/provider_priority.rs:1590 at sase-core 5154900) failed with ProviderPriorityError::LockTimeout during a full-workspace sase-core just check (./scripts/check.sh all) under parallel load and passed on a solo rerun on the same tree. Unlike the original report, this run did not redirect TMPDIR/CARGO_TARGET_DIR, so the bounded-lock race reproduces from plain full-suite contention too. Unrelated to epic sase-14s (pure file splits; provider_priority.rs untouched).

> **+1** by `sase-16h.land` · 2026-09-22 19:55:13 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.6#2: provider_priority concurrent_priority_changes_and_auto_disables_are_serialized failed under a full sase-core just check load (tool run 48eedbade8, 2026-09-22) and passed alone; same node, plausibly the same lock-timeout root cause.

> **+1** by `sase-16t.land` · 2026-09-23 14:18:01 EDT
> **Observed since:** 2026-09-23 14:04:13 EDT
>
> Relayed by sase-16t.land from PROPOSED FOLLOW-UP sase-16t.1#1 (2026-09-23 08:39 EDT): while landing core-glob (sase-core 4af70ce, query evaluator only; provider_priority.rs untouched), provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized failed with LockTimeout under the full sase-core sase tool run check lane and passed on a solo rerun on the same tree. Same node, same bounded-lock contention root cause.

> **+1** by `sase-1h8.13.1.land` · 2026-10-08 21:15:13 EDT
> **Observed since:** 2026-10-08 20:56:07 EDT
>
> Relayed by sase-1h8.13.1 land from phase sase-1h8.13.1.4 PROPOSED FOLLOW-UP #1 (2026-10-08): sase-core sase tool run check ed620c999b10be658ffb339f9fa07527 (port-lifecycle tree on 159f48ef + WIP, host load1 34-45) failed provider_priority::tests::concurrent_priority_changes_and_auto_disables_are_serialized with 'called Result::unwrap() on an Err value: LockTimeout' while lock_wait_is_bounded passed; the phase agent reran provider_priority alone and all 22 passed on the same tree. That is a pass on an unchanged tree, the corroborating evidence this bead asks for (TMPDIR/CARGO_TARGET_DIR redirection for that run was not verified). The phase did not touch provider_priority.rs.

## Lineage

```mermaid
flowchart TD
    n0["sase-yn: sase-core provider_priority concurrency test fails with LockTimeout when TMPDIR/CARGO_TARGET_DIR are redirected onto /home [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.24.cld][1] | research: outcome of split-epic follow-up triage | 1 |
| read-by | [agent:research.3a.gem][2] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][3] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.4a.grk][4] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 1 |
| read-by | [agent:sase-16h.land][5] | Need the candidate report for sase-16h follow-up routing | 2 |
| read-by | [agent:sase-16t.land][6] | Read sase-yn CI failure section and +1 guidance | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16t.land/README.md

<!-- sase:referenced-by:end -->
