# Bead: sase-1dn — just check fails at lint (symvision): 3 unused public tool symbols from sase-1cx.3 (HandoffSubmitResult, StarterResolution, owner\_ref)

[Bead Pages](../README.md) / sase-1dn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md) · **Size:** small
**Created:** 2026-09-30 16:31:10 EDT · **Closed:** 2026-10-01 13:26:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-180][1] | Same masking mechanism: a red first symvision stage hides later stages |
| related | [bead:sase-1cx][2] | Closed epic whose phase sase-1cx.3 (018061f6f2) introduced the three symbols; its landing note #4 misread them as clean because symvision was masked |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-180/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1cx/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `lint (symvision)`

Deterministic: `just symvision` (and the lint (symvision) stage of `sase tool run check`, run 10ad13d1995cb9191a95794c3ae6a615) reports these every run on master 7885562f54 plus the sase-1d5 landing's symvision fix:

- `HandoffSubmitResult` in `src/sase/tool/handoff_launch.py`
- `StarterResolution` in `src/sase/tool/starter.py`
- `owner_ref` in `src/sase/tool/owner.py`

All three came from 018061f6f2 (feat(tool): starter scoped tool runs with detach and handoff, sase-1cx.3). They were hidden until now: symvision stops at its first error category, and the sase-1d5 private-import error (`_scanner_rules_version`, `_store_growth_lines`) masked the unused-public stage. That is why the sase-1cx landing recorded "the 7 symvision symbols are clean". The sase-1d5 landing fixes that private-import error, which unmasks these.

Root cause: no non-test file imports these names (a `grep -rlw` over src finds only each defining file). Fix per the symvision decision hierarchy: privatize if they are used only in their own file, delete if dead, and add a pragma only for a real consumer symvision can't see. sase-1cx is closed, so no --epic-symbol re-key applies.

## Notes

[2026-10-01T17:26:51Z · 0uw] Verified: just symvision prints 'All public/private classes/functions are used properly!'; owner_ref deleted, HandoffSubmitResult/StarterResolution privatized, test imports updated.

## +1 Evidence

> **+1** by `sase-1d7.land` · 2026-09-30 19:54:55 EDT
> **Observed since:** 2026-09-30 19:29:47 EDT
>
> Reproduced at master 788a9311f8 while landing sase-1d7: just symvision lists HandoffSubmitResult (tool/handoff_launch.py), StarterResolution (tool/starter.py), owner_ref (tool/owner.py) as unused public; the three sase-1d7 symbols in the same run are fixed by the sase-1d7 landing.

> **+1** by `sase-1dq.land` · 2026-10-01 06:24:07 EDT
> **Observed since:** 2026-10-01 06:07:02 EDT
>
> Reproduced on clean master 0abe894140 by the sase-1dq land agent (proposed by sase-1dq.2--4, sase-1dq.6--1, sase-1dq.7): symvision src/sase still lists HandoffSubmitResult (tool/handoff_launch.py), StarterResolution (tool/starter.py), owner_ref (tool/owner.py). The fourth co-reported symbol, fit_next_word_ghost, was sase-1dq-caused and is removed in the sase-1dq landing.

## Lineage

```mermaid
flowchart TD
    n0["sase-1dn: just check fails at lint (symvision): 3 unused public tool symbols from sase-1cx.3 (HandoffSubmitResult, StarterResolution, owner_ref) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.34.final][1] | Confirm status of master CI repair beads for consolidated research report | 1 |
| read-by | [agent:research.34.grk][2] | Map current Master Gate lint and test failures to existing CI beads | 2 |
| read-by | [agent:sase-1dq.land][3] | Check whether pre-existing check failures from sase-1dq follow-ups are tracked | 2 |
| read-by | [agent:sase-1dr.5--1][4] | Cite the tracking bead for pre-existing symvision failures in the phase close note | 1 |
| read-by | [agent:sase-1dr.8][5] | Need whether this task tracks the pre-existing symvision failures | 1 |
| read-by | [agent:sase-1fs.2][6] | Need whether this unused-symbol task covers runner_kill_provenance | 1 |
| read-by | [agent:toobig-6y.test_xprompt_completion_spacer.0][7] | Need to decide whether this prior unused-public-symbol report tracks the current Symvision failures | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1dr.5.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dr.8/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.2/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-6y.test_xprompt_completion_spacer.0/README.md

<!-- sase:referenced-by:end -->
