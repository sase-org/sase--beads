# Bead: sase-1s2 — Runner module imports overwrite the process SIGTERM handler

[Bead Pages](../README.md) / sase-1s2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rq.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.land.md) · **Size:** small
**Created:** 2026-11-07 23:38:03 EST · **Closed:** 2026-11-12 19:15:56 EST

## Description

Proposed by sase-1rq.2.1.4.1.1 note #2 and independently by sase-1rq.2.1.4.1.3 note #9. At 539afb211e, importing sase.axe.run_agent_runner changes signal.getsignal(SIGTERM) from SIG_DFL to install_sigterm_handler._handler; line 87 installs soft=True at import. mentor_runner.py line 30 likewise installs a handler at import. Install handlers only in the owned runner entry lifecycle, preserving early production signal handling and existing shutdown semantics; imports must not replace the caller handler. Add fresh-interpreter import and real-entry signal tests. Root cause is precise; small scope. Search of all-status tasks and recent tasks found no duplicate; the global-state epic is topical, not the origin of these older side effects.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_runner.py:87; src/sase/axe/mentor_runner.py:30`

In a fresh interpreter, capture signal.getsignal(signal.SIGTERM), import sase.axe.run_agent_runner, and compare: SIG_DFL becomes a soft handler. Seen in monitors kyhnsmgpcjx9 and aa3fzgn042n3 as swallowed SIGTERM.

Any importing process, including pytest workers, inherits runner-specific signal behavior and can ignore termination.

## Notes

[2026-11-13T00:15:56Z · sase-1sd.land] Fixed by epic sase-1sd phase .2, commit 063c98293b: install_sigterm_handler moved from module scope into run_agent_runner.main() (soft) and mentor_runner.main() (hard). The sase-1sd lander confirmed on master that neither module installs at import (grep shows only the main() call sites). Covered by tests/axe/test_runner_import_sigterm.py (fresh-interpreter import plus real-entry signal tests).

## Lineage

```mermaid
flowchart TD
    n0["sase-1s2: Runner module imports overwrite the process SIGTERM handler [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Final eligibility check for seven independently recommended existing task beads | 2 |
| read-by | [agent:research.4a.cld][2] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.final][3] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][4] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][5] | Need 1ra.1 closeout, release/CI epic remainder, and candidate bodies truncated earlier | 3 |
| read-by | [agent:research.4a.mus][6] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][7] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][7] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][7] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][7] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][7] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][7] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][7] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][7] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][7] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][7] | Check whether related contention beads recurred in this inventory | 1 |
| read-by | [agent:sase-1sd.land][8] | Need task bead status for epic landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->
