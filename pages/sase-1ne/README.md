# Bead: sase-1ne — Managed-tmp reaper fails every run on read-only (0555) test-vault dirs in agent-tmp and still reports ok

[Bead Pages](../README.md) / sase-1ne

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.9b` · **Size:** medium
**Created:** 2026-10-20 12:25:28 EDT · **Closed:** 2026-10-26 13:49:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-11h][1] | sase-11h.3 owns propagation of cleanup-owner failures; managed_tmp_reap still reports ok with failed=197 |
| related | [bead:sase-1bw][2] | Same reaper, different blocker: sase-1bw keeps the dead-launch pass from reclaiming (liveness incomplete); this bead keeps the ordinary age pass from reclaiming (remove_dir_all fails) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-11h/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1bw/README.md

<!-- sase:links:end -->

## Description

The age-horizon pass of the managed-tmp reaper removes directories with `fs::remove_dir_all` (sase-core `crates/sase_core/src/managed_tmp.rs` `remove_snapshot`). POSIX refuses to unlink entries inside a directory without owner write permission. Bob-cli test runs leave `bob-cli-complete-vault-<pid>-<ns>-<n>/vault` directories with mode 0555 and 0444 files inside agent TMPDIRs (`~/.cache/sase/tmp/agent-tmp/<launch key>/`). After the horizon expires, every such launch dir is selected and its removal fails, on every run.

Evidence on apollo, 2026-10-20 at sase 2648c7cdd and core b664b15b:
- The housekeeping `managed_tmp_reap` at 12:04:45 EDT reported `selected=198 removed=1 failed=197 ordinary_selected=198 ordinary_removed=1 ordinary_reclaimable_bytes=2237092017`, and `Structured job result: ok`. The failed count has been about 190-220 on every run in the retained log.
- `find ~/.cache/sase/tmp/agent-tmp -type d ! -writable` lists 295 directories, all `bob-cli-complete-vault-*/vault` with mode `dr-xr-xr-x`. 222 of the 261 agent-tmp entries contain one. agent-tmp totals 7.6 GB.
- Per-entry `removal_errors` are not logged by the chop, so the exact error string has not been seen. Confirm it first by logging or returning `removal_errors`. A dry-run `sase disk reap -j` cannot show it.

Fix:
1. In sase-core, before removing a tree the reaper owns, add owner write permission (u+w) to directories it owns. Do not follow symlinks, stay inside the managed root, and keep the existing fail-closed checks. A retry of `remove_dir_all` after the permission fix-up is enough.
2. Add a Rust test with a 0555 nested directory, then move sase's `sase-core-revision.txt` pin.
3. Surface removal failures: either log the first few `removal_errors` in the chop output, or make a nonzero `failed` produce a non-ok structured status. Today the job says `ok` with 197 failures.
4. Optionally, separately: the bob-cli test that builds the "complete vault" fixture should restore permissions on teardown. That lives in the bob-cli repo and is not required for this fix.

Related but different: sase-1bw (liveness incomplete because of SSH sessions) blocks the dead-launch pass, and this defect blocks the ordinary age pass. Both keep apollo's scratch from being reclaimed.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/managed_tmp.rs remove_snapshot (fs::remove_dir_all); src/sase/scripts/sase_chop_managed_tmp_reap.py status`

On apollo: find ~/.cache/sase/tmp/agent-tmp -type d ! -writable lists 295 bob-cli-complete-vault-*/vault dirs (mode 0555). The housekeeping managed_tmp_reap logs selected=198 removed=1 failed=197 every hourly run, and the structured result is still ok.

The ordinary age backstop never reclaims about 2.2 GB of stale agent TMPDIRs on apollo, which had 18 GB free after the 2026-10-20 ENOSPC, and the failure is invisible in structured job status.

## Notes

[2026-10-20T19:07:13Z · sase-1nf.2] Verification evidence from the landed core phase (sase-1nf.1, ToolRun 9ec26ebae270dea7b7dbf5d28f0e47bf): just check passed with Rust tests for removing 0555 nested trees, preserving an outside 0555 symlink target, retaining the 0500 bucket failure, and removing a dead-launch 0555 tree. Reap-sase binding/job tests passed in ToolRun 23c5a914440c3cbc083925a2cde40076 (25 passed), including managed_tmp_reap check_error plus bounded removal-error logging and incomplete-only non-error status. Production host reclaim acceptance remains for the epic land agent.

[2026-10-26T17:49:24Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Fixed by sase-core 6f354df4 (2026-10-20, 'repair 0555 trees and exempt system-service sessions'; managed_tmp.rs:1722 adds u+wx before removal), which is an ancestor of the sase-core-revision.txt pin f95690648d. Note #1 records the reap job's check_error and removal-error logging tests, and read-only ssh shows 0 non-writable dirs left under apollo's ~/.cache/sase/tmp/agent-tmp. The sase-1nf lander may close it.

## References

- file:explicit:56d4cfee82043e7780893450

## Lineage

```mermaid
flowchart TD
    n0["sase-1ne: Managed-tmp reaper fails every run on read-only (0555) test-vault dirs in agent-tmp and still reports ok [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9b][1] | Verify links and status after a timed-out link command | 1 |
| read-by | [agent:sase-1nf.2][2] | Need the tracked production acceptance before recording this phase's core test evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.2/README.md

<!-- sase:referenced-by:end -->
