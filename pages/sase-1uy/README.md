# Bead: sase-1uy — Terminology guard rejects documented legacy gate spellings

[Bead Pages](../README.md) / sase-1uy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-ai.test\_admission.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ai.test_admission.0/README.md) · **Size:** small
**Created:** 2026-11-22 12:49:46 EST · **Closed:** 2026-11-22 15:41:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ar][1] | The documented compatibility spellings are the same legacy aliases covered by the completed retirement task. |
| related | [bead:sase-1sr][2] | The schema correction also edits notification-gates.md, so coordinate page edits. |
| related | [bead:sase-1uw][3] | Both involve docs/reference/automation/notification-gates.md; coordinate wording work with the existing word-budget split. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ar/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sr/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uw/README.md

<!-- sase:links:end -->

## Description

The stale-shell-phrase guard rejects two compatibility spellings that notification-gates.md documents as still accepted. Decide whether to reword that compatibility section or explicitly allowlist the accurate migration examples, coordinating with existing work on the same page.

---

\## CI failure

- **Node:** `tests/test_sase_turn_terminology.py::test_current_docs_skills_and_memory_avoid_stale_shell_phrases`

The node failed on a direct targeted pytest run and on two separate recorded check runs at the same tree. Each reports the same two phrases in docs/reference/automation/notification-gates.md; the latest run classifies this as KNOWN, while the admission suite passes.

## Notes

[2026-11-22T20:41:47Z · sase-1ux.land] Caused by epic sase-1ux: phase sase-1ux.2 commit 1c4c89f6b4 trimmed notification-gates.md under the word cap and introduced the literal stale phrases '--next-fork shell' and '"fork": "shell"'. Fixed by the sase-1ux land agent's commit (same turn as this close): the compatibility sentence now says 'the --next-fork value shell' and 'a "fork" key of "shell"', keeping the documented retired spellings without the guarded phrases. Verified: tests/test_sase_turn_terminology.py 3 passed; tools/check_docs reports no notification-gates.md error (5,662 words).

## +1 Evidence

> **+1** by `1f7` · 2026-11-22 13:05:40 EST
> **Observed since:** 2026-11-22 12:28:33 EST
>
> Independent reproduction at unmodified HEAD 8cfdf6c2ee1488a312d29af8596957ee2eda5386 during approved running-field import-cycle verification. Recorded check 213943eade02826f091c8cae17601735 and a baseline-only targeted rerun both fail the same stale-shell-phrase guard; import cleanup was removed for the baseline run and restored afterward. The two legacy spellings remain in notification-gates.md.
>
> **References:** file:explicit:fb3b0893a0450548d6578545

## References

- file:explicit:b98709fd7a56b82e027db469
- file:explicit:fb3b0893a0450548d6578545

## Lineage

```mermaid
flowchart TD
    n0["sase-1uy: Terminology guard rejects documented legacy gate spellings [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1f7][1] | Confirm duplicate terminology failure found by import-cycle verification | 1 |
| read-by | [agent:sase-1ux.4][2] | Check if terminology test failure already has an owner | 1 |
| read-by | [agent:sase-1ux.land][3] | Check follow-up bead status proposed by sase-1ux.4 | 1 |
| read-by | [agent:toobig-ai.test_admission.0][4] | Confirm the created CI failure evidence and its first related link before finalizing it. | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1f7/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ux.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ai.test_admission.0/README.md

<!-- sase:referenced-by:end -->
