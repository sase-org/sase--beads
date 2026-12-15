# Bead: sase-gb — write\_sdd\_files projects plan header sections before validating, so a malformed header raises a bare ValueError

[Bead Pages](../README.md) / sase-gb

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-g4.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.land/README.md) · **Size:** small
**Created:** 2026-08-06 11:17:05 EDT · **Closed:** 2026-08-06 15:14:27 EDT

## Description

Proposed by phase bead sase-g4.4 (epic sase-g4). Not caused by that epic: this is the same pre-existing defect shape sase-g4.4 fixed at the archive boundary, at a second boundary the epic's phase description did not name.

src/sase/sdd/_write.py::write_sdd_files calls project_plan_header_sections() at line 85 and only then calls validate_plan_for_commit() at line 95. project_plan_header_sections() upserts the PARENT/PROMPT/BEAD sections, and the Rust binding refuses to update a document whose existing header block is invalid, so a malformed source escapes as a bare 'validation: <reason>' ValueError with no path, no line, no code, and no remedy -- precisely the failure mode that produced epic sase-g4 in the first place.

sase-g4.4 fixed the identical ordering in src/sase/sdd/plan_archive.py::archive_plan_file (commit b08862001): validate_plan_for_commit() now runs before projection, so the caller gets the actionable header-invalid diagnostic (path, line, code, reason, remedy) and nothing is written. The comment at plan_archive.py:112-117 records why the reorder is safe -- projection only rewrites derived header sections into canonical form, so a document that fails validation before projection would fail identically after it.

Live caller: src/sase/axe/run_agent_exec_plan_accept.py:461.

Reachability note: after sase-g4, the approval gate rejects a malformed plan before this path runs for approved plans, so this is defence in depth rather than a currently-reproducing user-visible failure. It is worth closing because it is the last known instance of the shape, and any future non-approval caller of write_sdd_files reintroduces the bad error.

Scope: apply the same reorder in _write.py (validate the pre-projection content, passing the source path), and add a test asserting that a malformed header block raises the actionable diagnostic and that no SDD file was written. Mirror tests/sdd/test_plan_archive.py::test_archive_rejects_malformed_header_before_writing_destination.

## Notes

[2026-08-06T19:14:27Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. Each was verified as described but none is currently costing anyone anything: sase-fm — 'note' really is missing from _MUTATING_VERBS in src/sase/main/bead_fast_path.py (confirmed at HEAD: the frozenset is {'+1','close','create','open','ref','rm','update'}), but it is a sandbox-guard bypass with no observed bad write, so it protects tests from themselves rather than protecting production state. sase-fn — unreachable epic-path code in run_agent_exec_plan_accept.py; a cleanup with zero behavioral consequence either way. sase-gb — confirmed at HEAD that src/sase/sdd/_write.py still projects (line 85) before validating (line 95), but the bead itself records that sase-g4's approval gate rejects a malformed plan before this path runs, making it defence in depth against a future non-approval caller. sase-gd — the dry-run 'Archived' line does overclaim, but sase-g4 already removed the specific defect that line once hid. sase-ga — a leading unknown plan-header key going undiagnosed is, in the bead's own words, 'small but real', and the fix lives cross-repo in sase-core with a false-positive risk on ordinary prose bullets. Reopen any of these with a +1 if one actually bites — sase-fm in particular is worth a +1 the moment an unsandboxed 'sase bead note' is seen writing outside a test's store.

## Lineage

```mermaid
flowchart TD
    n0["sase-gb: write_sdd_files projects plan header sections before validating, so a malformed header raises a bare ValueError [closed]"]
```
