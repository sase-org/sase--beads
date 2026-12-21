# Bead: sase-21t — Repair master CI and answer the SASE 0.19.1 qualification gate

[Bead Pages](../README.md) / sase-21t

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.land`
**Created:** 2026-12-20 16:49:49 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/repair_master_ci_and_answer_qualification_gate.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md

<!-- sase:links:end -->

## Description

Master Gate and the scheduled Full CI are green on a master tip that contains the repairs, and the sase-1zz.6.4.2 qualification gate has been answered with Recheck and verifiable evidence so qualification of PR 327 can resume.

## Notes

[2026-12-20T22:03:53Z · 1pb--code] DISCOVERED ISSUE: Independently reproduced both the macro literal and TUI budget failures covered by sase-21t.1 during forced-reuse verification at 76a9dce932. Tool run f3e1ec97a4d98da02c483f6d83ad6c70 reported 68,360 passed, 21 skipped and these two failures. Both failed again in isolation. The sole macro finding is the existing %xprompts_enabled:false literal with %clan(disabled, summary=[[off]]) in tests/test_directive_edit.py:302. tools/tui_import_closure --diff HEAD measured 11,907,433 bytes at HEAD and 11,907,472 with forced reuse, a 39-byte increase in _wipe_execute with no module changes. This fits the 6,250-byte margin measured by sase-21t.1.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21t.1](sase-21t.1.md) | Repair the four deterministic Master Gate failures | ✓ closed | small | 2026-12-20 | 1 | 1 |
| [sase-21t.2](sase-21t.2.md) | Make the scheduled Full CI visual-test job green | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21t.3](sase-21t.3.md) | Verify green CI on the repaired master tip and answer the qualification gate | ◐ in_progress | small | 2026-12-20 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21t: Repair master CI and answer the SASE 0.19.1 qualification gate [in_progress]"]
    n1["sase-21t.1: Repair the four deterministic Master Gate failures [closed]"]
    n2["sase-21t.2: Make the scheduled Full CI visual-test job green [closed]"]
    n3["sase-21t.3: Verify green CI on the repaired master tip and answer the qualification gate [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21t.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.1/README.md) | [sase-21t.1](sase-21t.1.md) | 1 |
| [bbugyi200.athena.sase-21t.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.2/README.md) | [sase-21t.2](sase-21t.2.md) | 1 |
| [bbugyi200.athena.sase-21t.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.3/README.md) | [sase-21t.3](sase-21t.3.md) | 0 |
| [bbugyi200.athena.sase-21t.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.land/README.md) | [sase-21t](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad4fc94`](https://github.com/sase-org/sase/commit/ad4fc94acb6461d06fe43150424a3aede3adf8c3) | fix(ci): repair Master Gate tests and defer commit work on TUI startup | [sase-21t.1](sase-21t.1.md) | 2026-12-20 17:52:14 EST |
| sase | [`ff4ca2e`](https://github.com/sase-org/sase/commit/ff4ca2e262da8603fb1d517b008c7b9d28da9830) | fix(tui): repair Full CI visual-test and keep named procs off pending SASE CONTEXT lanes | [sase-21t.2](sase-21t.2.md) | 2026-12-20 22:20:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pb--code][1] | Check for active repair of master CI, specifically the new macro terminology failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pb.md

<!-- sase:referenced-by:end -->
