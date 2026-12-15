# Bead: sase-gd — sase bead work --dry-run prints a green Archived line it never attempted

[Bead Pages](../README.md) / sase-gd

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-g4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.land/README.md) · **Size:** small
**Created:** 2026-08-06 11:18:09 EDT · **Closed:** 2026-08-06 15:14:27 EDT

## Description

Proposed by phase bead sase-g4.5 and named in epic sase-g4's plan as an explicit out-of-scope follow-up. Not caused by sase-g4.

src/sase/bead/cli_work_from_plan.py:203-207 prints

  ✓ Archived        <destination> (preview; no files written)

during --dry-run. That line is rendered from plan_archive_destination(), which only computes a path; archive_plan_file() is never called on the dry-run path. The preview therefore reports success for a step it did not exercise.

This is the misleading output that hid epic sase-g4's defect: a --dry-run of the malformed selection_soundness.md plan exited 0 and printed that green line for the exact step that then failed the real launch. sase-g4 made that specific failure impossible before the archive is reached (the up-front validation now rejects a malformed header block, verified: 'sase bead work <malformed> --dry-run' now fails at validation), but the preview line still claims more than it checked for any other archive-time failure -- a write permission problem, a full disk, a projection failure from some other cause.

Scope: make the dry-run line honest. Options to weigh: reword it so it states only what was computed (the destination), or give archive_plan_file a genuine no-write dry-run mode that runs formatting, validation, and projection against a temp target and reports the real outcome. The second is more work but is the only version that actually previews the archive. Pin whichever lands with a test on the dry-run rendering.

## Notes

[2026-08-06T19:14:27Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. Each was verified as described but none is currently costing anyone anything: sase-fm — 'note' really is missing from _MUTATING_VERBS in src/sase/main/bead_fast_path.py (confirmed at HEAD: the frozenset is {'+1','close','create','open','ref','rm','update'}), but it is a sandbox-guard bypass with no observed bad write, so it protects tests from themselves rather than protecting production state. sase-fn — unreachable epic-path code in run_agent_exec_plan_accept.py; a cleanup with zero behavioral consequence either way. sase-gb — confirmed at HEAD that src/sase/sdd/_write.py still projects (line 85) before validating (line 95), but the bead itself records that sase-g4's approval gate rejects a malformed plan before this path runs, making it defence in depth against a future non-approval caller. sase-gd — the dry-run 'Archived' line does overclaim, but sase-g4 already removed the specific defect that line once hid. sase-ga — a leading unknown plan-header key going undiagnosed is, in the bead's own words, 'small but real', and the fix lives cross-repo in sase-core with a false-positive risk on ordinary prose bullets. Reopen any of these with a +1 if one actually bites — sase-fm in particular is worth a +1 the moment an unsandboxed 'sase bead note' is seen writing outside a test's store.

## Lineage

```mermaid
flowchart TD
    n0["sase-gd: sase bead work --dry-run prints a green Archived line it never attempted [closed]"]
```
