# Bead: sase-1a9 — just lint fails at toobig: src/sase/tool/executor.py has 1168 lines (limit 1000)

[Bead Pages](../README.md) / sase-1a9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-18j.10.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.10.land/README.md) · **Size:** medium
**Created:** 2026-09-25 22:17:12 EDT · **Closed:** 2026-10-26 13:53:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18j][1] | sase-18j.4/.6/.7/.9 grew executor.py past the 1000-line toobig limit before sase-18j.10 |
| related | [bead:sase-18j.10][2] | sase-18j.10 note #1/#2: phase 10.1 grew executor.py from 1113 to 1168 lines |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18j/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18j/sase-18j.10.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `src/sase/tool/executor.py`

`just toobig` (and therefore `just lint`, which CI's lint and master-gate jobs run) fails deterministically: `VIOLATION: src/sase/tool/executor.py has 1168 lines (limit: 1000)`. Reproduced on clean master `4ee966cd56` with `just toobig`. Line count does not vary between runs, so this is not a flake.

The file was already over the limit before epic sase-18j.10 (1113 lines at `7cb835953`, reported on sase-18j.10 note #1 by sase-17x.13.10.land, attributed to sase-18j.4/.6/.7/.9). Phase sase-18j.10.1 (`ff5412bbb6`) grew it to 1168. `just check` does not run this gate (Justfile: the toobig_split routine owns splits). The E3 landing does not split the file. Proposed by the sase-18j.10 discovered-issue notes.

---

\## CI failure

- **Node:** `src/sase/tool/executor.py`

Static line count. just toobig reports the same 1168-line violation on every run; nothing is timing-dependent.

## Notes

[2026-10-26T17:53:46Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. src/sase/tool/executor.py is now 22 lines (split since), and 'toobig src 1000 850 700' reports every file within the 700 info limit on HEAD.

## +1 Evidence

> **+1** by `sase-19x.land` · 2026-09-26 14:29:40 EDT
> **Observed since:** 2026-09-26 14:14:08 EDT
>
> Proposed by sase-19x.8 note #2: just toobig reports src/sase/tool/executor.py at 1168 lines, above the 1000-line limit, on clean base; same file and static violation.

## Lineage

```mermaid
flowchart TD
    n0["sase-1a9: just lint fails at toobig: src/sase/tool/executor.py has 1168 lines (limit 1000) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2v.grk][1] | Map current Master Gate failures to existing CI task beads | 1 |
| read-by | [agent:research.34.grk][2] | Need Master Gate failure beads and green-CI epic context to diagnose why master is red | 1 |
| read-by | [agent:toobig-9w.stop_orchestrator_main.0][3] | Compare the prior executor toobig violation with the two current test-file violations. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2v.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9w.stop_orchestrator_main.0/README.md

<!-- sase:referenced-by:end -->
