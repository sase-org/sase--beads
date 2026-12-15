# Bead: sase-gh — Add a re-import regression check to sase-core's wheel-smoke and release-plz smoke steps

[Bead Pages](../README.md) / sase-gh

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-gg.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.land/README.md) · **Size:** small
**Created:** 2026-08-06 14:53:45 EDT · **Closed:** 2026-08-06 15:14:46 EDT

## Description

Proposed by phase bead sase-gg.4 (epic sase-gg) as a PROPOSED FOLLOW-UP; independently verified while landing that epic.

WHAT IS MISSING: sase-core's wheel-smoke CI job (crates/sase_core_py, .github/workflows/ci.yml) and the release-plz smoke step only exercise a plain 'import sase_core_rs'. That check passes even when the package init is broken in exactly the way that caused the sase-repo CI storm tracked by sase-fs, because the defect only surfaces on a RE-import while the compiled submodule stays cached.

THE DEFECT IT WOULD HAVE CAUGHT: maturin's generated sase_core_rs/__init__.py reads a bare 'sase_core_rs' on line 3 that the file never binds; it resolves only via importlib's cache-miss setattr(parent, child, module) side effect. Evicting or swapping the parent package while sase_core_rs.sase_core_rs stays cached makes the next import take the cache-hit path, skip that setattr, and raise 'NameError: name sase_core_rs is not defined', poisoning every later import in the process. Every published wheel through 0.18.4 carries this; the plain-import smoke never noticed across the entire release history.

REPRO (fails on published 0.18.4, passes on the PR #89 build):

    python -c "import sys, importlib; import sase_core_rs; del sys.modules['sase_core_rs']; importlib.import_module('sase_core_rs')"

SCOPE: add that eviction+re-import assertion to the wheel-smoke job and to the release-plz smoke step in sase-org/sase-core, so a regression in the package init is caught before a wheel is published to PyPI rather than by a downstream test suite.

ORDERING: land after sase-org/sase-core PR #89 ('fix(core-py): bind the extension module explicitly in the package init') merges — the check fails against the current package init by design, since that is the defect PR #89 fixes.

RELATED: sase-fs (the downstream symptom in this repo's CI); epic sase-gg (root cause + downstream containment). Distinct from both: this is a pre-existing gap in sase-core's own pre-publish gating, not caused by epic sase-gg, and its remediation lives in a different repo. sase-core work is tracked in this bead store by precedent (see sase-bh).

## Notes

[2026-08-06T19:14:46Z · uc] Backlog triage 2026-08-06 (master 25285417d), closed as one group. sase-ge — the three consecutive master runs that failed in GitHub's own 'Set up job' step (31114984919, 31116699976, 31118652934) are real and did cost epic sase-fq a landing round trip, but the cause is a hosted-runner incident, not repo state; the remediation is either a retry wrapper or a legibility annotation for a transient upstream problem. Refile if setup-phase failures keep costing landings once the current incident window has passed, since the cheap half (option 2, classify rather than retry) stays valid. sase-g8 — a sase-core fixture flake ('fatal: could not parse HEAD') observed exactly once in run 31099595038 that passed on a re-run of the same tree; one occurrence is not enough signal to chase a race, so refile with a second occurrence. sase-gh — explicitly ordered after sase-org/sase-core PR #89 merges, and that PR is still OPEN as of 2026-08-06 (verified via gh pr view); the check it adds fails by design against the current package init, so it cannot land yet. Refile once PR #89 merges.

## Lineage

```mermaid
flowchart TD
    n0["sase-gh: Add a re-import regression check to sase-core's wheel-smoke and release-plz smoke steps [closed]"]
```
