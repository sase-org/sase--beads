# Bead: sase-f9 — Clear the stale design and artifact references sase bead doctor reports

[Bead Pages](../README.md) / sase-f9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ez.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ez.land/README.md) · **Size:** medium
**Created:** 2026-08-03 17:39:32 EDT · **Closed:** 2026-08-05 15:01:19 EDT

## Description

Proposed by sase-ez.5 during epic sase-ez (plans:202608/revert_bead_reprefix_epic.md) and re-verified by sase-ez.land on 2026-08-03 at HEAD 943ffd0d3.

'sase bead doctor' for the sase project reports a persistent backlog of stale references that predates and is unrelated to that epic:

- WARNING: missing or malformed bead design references (14): sase-1p, sase-1s, sase-1t, sase-26, sase-4z, sase-54, sase-8n, sase-8o, sase-8p, sase-8q, sase-8r, sase-8s, sase-g, sase-n. These point at absolute paths under a since-removed /home/bryan/projects/github/sase-org/sase checkout, at ~/.sase/plans files that no longer exist, at bare 'plan.md', and at pytest tmpdir paths captured from a test run (for example sase-8q -> .../sase_22/.sase-check-tmp.*/pytest-of-bryan/...).
- WARNING: bead design reference owner mismatches (14): every phase sase-5l.1 through sase-5l.14 points at sdd/plans/202607/sase_doctor_diagnostics.md, whose frontmatter names the parent sase-5l rather than each phase.
- WARNING: unresolvable artifact references (1): sase-c6 -> bead:sase-bl.
- NOTE: 452 redundant close events across 314 beads.

Impact: doctor can never report clean for the sase project, so real regressions are hidden in the noise. sase-ez.5 had to hand-audit these to prove the epic added none of them.

Scope: fix or clear each class. The pytest-tmpdir design refs look like beads created by tests against the live store and are probably better removed than repaired; decide that explicitly. For the sase-5l.* owner mismatches, decide whether a phase bead pointing at its epic plan should be accepted rather than warned. Confirm afterwards that 'sase bead doctor' is clean or that every remaining line is intentional.

## Lineage

```mermaid
flowchart TD
    n0["sase-f9: Clear the stale design and artifact references sase bead doctor reports [closed]"]
```
