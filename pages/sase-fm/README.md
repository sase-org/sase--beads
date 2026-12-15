# Bead: sase-fm — sase bead note fast-path skips the write-sandbox guard (\_MUTATING\_VERBS omits note)

[Bead Pages](../README.md) / sase-fm

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fb.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fb.land/README.md) · **Size:** small
**Created:** 2026-08-05 18:32:33 EDT · **Closed:** 2026-08-06 15:14:27 EDT

## Description

Discovered while diagnosing epic sase-fb (bead_close_publication_loss.md, 'Adjacent issue found while diagnosing'). _MUTATING_VERBS in src/sase/main/bead_fast_path.py is {"+1", "close", "create", "open", "ref", "rm", "update"} and does not include "note", so _is_mutating_verb("note") is False and a 'sase bead note' fast-path run skips assert_bead_store_write_sandboxed (added by sase-9l.2's deny-by-default write guard) even though it writes an event and commits. This is a write-sandbox guard bypass specific to the note verb, not a cause of the bead-close publication loss sase-fb fixes. Fix: add "note" to _MUTATING_VERBS so the fast-path note verb is sandboxed identically to the other mutating verbs; add regression coverage that a sandboxed test run rejects an unguarded 'sase bead note' fast-path mutation the same way it already rejects close/create/etc.

## Notes

[2026-08-06T19:14:27Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. Each was verified as described but none is currently costing anyone anything: sase-fm — 'note' really is missing from _MUTATING_VERBS in src/sase/main/bead_fast_path.py (confirmed at HEAD: the frozenset is {'+1','close','create','open','ref','rm','update'}), but it is a sandbox-guard bypass with no observed bad write, so it protects tests from themselves rather than protecting production state. sase-fn — unreachable epic-path code in run_agent_exec_plan_accept.py; a cleanup with zero behavioral consequence either way. sase-gb — confirmed at HEAD that src/sase/sdd/_write.py still projects (line 85) before validating (line 95), but the bead itself records that sase-g4's approval gate rejects a malformed plan before this path runs, making it defence in depth against a future non-approval caller. sase-gd — the dry-run 'Archived' line does overclaim, but sase-g4 already removed the specific defect that line once hid. sase-ga — a leading unknown plan-header key going undiagnosed is, in the bead's own words, 'small but real', and the fix lives cross-repo in sase-core with a false-positive risk on ordinary prose bullets. Reopen any of these with a +1 if one actually bites — sase-fm in particular is worth a +1 the moment an unsandboxed 'sase bead note' is seen writing outside a test's store.

## Lineage

```mermaid
flowchart TD
    n0["sase-fm: sase bead note fast-path skips the write-sandbox guard (_MUTATING_VERBS omits note) [closed]"]
```
