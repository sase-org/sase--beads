# Bead: sase-zw.8.7.8 — Complete the remaining retention landing contracts

[Bead Pages](../README.md) / [sase-zw.8.7](sase-zw.8.7.md) / sase-zw.8.7.8

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zw.8.7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-zw.8.7.land.md) · **Assignee:** `sase-zw.8.7.8.land`
**Created:** 2026-09-15 18:33:20 EDT
**Plan:** [202609/retention\_landing\_contracts.md](https://github.com/sase-org/sase--plans/blob/main/202609/retention_landing_contracts.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/retention_landing_contracts.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/retention_landing_contracts.md

<!-- sase:links:end -->

## Description

Retention preserves changing protections and active borrowers, stays bounded, reports complete owner outcomes, and passes supported-build and host acceptance.

## Notes

[2026-10-12T18:23:59Z · 0zu--code] DISCOVERED ISSUE: managed-tmp dead-launch and pressure passes keep every launch scratch whenever any of the user's own processes has an unreadable /proc/<pid>/environ. On apollo (2026-10-12) that left 28–31 GiB under ~/.cache/sase/tmp/cargo-targets while free space was far below managed_tmp.pressure.min_available_bytes (32 GiB).

This is not a duplicate of closed sase-15q (service env missing SASE_TMPDIR; the reaper now sees ~/.cache/sase/tmp) or canceled sase-yr (per-bead dirs under /mnt/poseidon). The tmp root is correct; liveness is stuck incomplete.

Maps onto remaining phases of this epic:
- sase-zw.8.7.8.1 (scratch traversal / launch liveness)
- sase-zw.8.7.8.4 (bounded owner inventory)
- sase-zw.8.7.8.5 (owner errors stay visible)

\## Evidence (apollo, user bryan, 2026-10-12)

`sase disk reap` (PATH=$HOME/.local/bin:$PATH, cwd ~):
- preview: managed_tmp_reaper dry_run 5.6 GiB; skipped=160, incomplete=146; cargo-targets=2 among reclaimable; three workspace_compact rows with failed=0
- apply: managed_tmp_reaper apply 3.6 GiB (gh-diffs=6, cargo-targets=2); skipped=156, failed=84, incomplete=142; artifact_run_retention blocked (authoritative_protection_unavailable); workspace_compact gh_sase-org__sase error: timed out after 120s
- later preview: managed_tmp_reaper still skipped=157–160, incomplete=143–146; cargo-targets tree still 28 GiB / 39 dirs

Manual cargo-targets reaper (plan:202610/apollo_disk_cleanup.md step 3) aborted: `ABORT: cannot inspect live pid 1138 (systemd)`. That pid is `/usr/lib/systemd/systemd --user`, STAT=Ss, `/proc/1138/environ` mode 400 and Permission denied (non-dumpable). The plan's allowlist (sshd, sshd-session, ssh-agent, gpg-agent, (sd-pam), zombies) does not include user systemd, so the step was skipped rather than weakening the guard.

The same class of unreadable environ (sshd, ssh-agent, gpg-agent, (sd-pam), zombies, and now systemd --user) is what the managed-tmp procfs liveness observer treats as "liveness incomplete", so dead-launch and pressure keep the whole cargo-targets tree.

\## Related symptoms, same host and session

1. `sase disk list` scan budget hides the 28 GiB tree:
   `partial scan: /home/bryan/.cache/sase/tmp/cargo-targets: skipped; shared scan budget exhausted`
   plus `managed tmp root partial listing: scan budget exhausted before listing directory`. Listed managed_tmp rows are a few MiB; unattributed filesystem is 143.6 GiB.

2. `workspace_compact` fails when `~/.local/bin` is not on PATH. Reproduced with `PATH=/usr/bin:/bin ~/.local/bin/sase disk reap`:
   `workspace_compact error FileNotFoundError: [Errno 2] No such file or directory: 'sase'`
   for gh_bobs-org__bob-cli, gh_bbugyi200__job, and gh_sase-org__sase. With PATH including ~/.local/bin the compact rows run (sase compact later timed out at 120s on apply).

\## Impact

apollo `/` started at 187G used / 5.9G free (97%). After owner reap, deleting sase-core/target, stale /tmp scratch, Swift 6.1.2 copies, and `uv cache prune`, it is 146G used / 48G free (76%). The remaining ~28 GiB cargo-targets tree is the largest regenerable hold-out and is exactly what the managed-tmp reaper is supposed to reclaim under pressure.

Filed from approved bob-cli plan plan:202610/apollo_disk_cleanup.md (sase_core_target=all, old_swift=yes). No new task bead: this epic already owns launch liveness, inventory bounds, and owner-error reporting.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-zw.8.7.8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zw.8.7.8.land/README.md) | [sase-zw.8.7.8](sase-zw.8.7.8.md) | 0 |
