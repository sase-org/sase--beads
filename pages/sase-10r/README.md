# Bead: sase-10r — Reclaim apollo root disk and stop SASE build scratch from refilling it

[Bead Pages](../README.md) / sase-10r

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.0l` · **Assignee:** `sase-10r.land`
**Created:** 2026-09-14 06:56:20 EDT · **Closed:** 2026-09-14 11:30:56 EDT
**Plan:** [202609/apollo\_disk\_reclaim\_1.md](https://github.com/sase-org/sase--plans/blob/main/202609/apollo_disk_reclaim_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/apollo_disk_reclaim_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/apollo_disk_reclaim_1.md

<!-- sase:links:end -->

## Description

apollo's root filesystem regains roughly 100G of free space without disturbing running agents, and per-launch cargo targets plus per-checkout pytest scratch are reclaimed automatically so the disk does not refill.

## Notes

[2026-09-14T15:30:56Z · 0kk--code] All three phases are now complete. Phase 1 performed the apollo emergency reclaim over SSH with no repo changes; apollo / is currently 193G size, 90G used, 104G available (47%). Phase 2 was corrected in this turn after the earlier false close: runner-exit scratch cleanup now removes only launch-owned scratch when procfs liveness says nothing still uses it, and the Rust managed-tmp owner applies the 1h low-free-space pressure age through an additive wire/config field while reporting the effective age. Phase 3 sibling pytest scratch reaping was already landed. Follow-up dispositions: the remaining ~146M root-owned apollo Trash _cacache residue is a one-off sudo/host-ownership issue, not SASE product work, so no task bead was created. The old phase-2 full-suite failures were either already represented by existing tasks (for example sase-10p for monitor/start.py, sase-wt for sys.executable-with-space shebangs, and closed sase-w6 for macOS /tmp symlink expectations) or were not reproduced by this turn's focused/current verification before unrelated lint gates stopped just check. The phase-3 monitor_records/project_records Symvision issue already exists as task sase-10q. Today's unrelated core clippy and main Symvision gate failures were routed to active Green CI epic sase-10w. Coordination notes were added to sase-zw.8.5 and sase-zw.8 so their pressure-contract work preserves pressure_low_free_space_min_age_seconds and pressure_effective_min_age_seconds. sase-core-revision.txt still needs the normal ratchet after the core commit publishes.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-10r.1](sase-10r.1.md) | Emergency reclaim on apollo | ✓ closed | small | 2026-09-14 | 0 | 0 |
| [sase-10r.2](sase-10r.2.md) | Runner-exit scratch cleanup and low-free-space pressure reaping | ✓ closed | medium | 2026-09-14 | 0 | 0 |
| [sase-10r.3](sase-10r.3.md) | Reap sibling pytest scratch roots | ✓ closed | small | 2026-09-14 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-10r: Reclaim apollo root disk and stop SASE build scratch from refilling it [closed]"]
    n1["sase-10r.1: Emergency reclaim on apollo [closed]"]
    n2["sase-10r.2: Runner-exit scratch cleanup and low-free-space pressure reaping [closed]"]
    n3["sase-10r.3: Reap sibling pytest scratch roots [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.kellys\_mbp.sase-10r.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.kellys_mbp.sase-10r.3/README.md) | [sase-10r.3](sase-10r.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`df5fbba`](https://github.com/sase-org/sase/commit/df5fbbaccf07646c34dfcf75eb3bd74f30ef4d71) | fix(test): reap sibling pytest scratch roots | [sase-10r.3](sase-10r.3.md) | 2026-09-14 07:56:13 EDT |
