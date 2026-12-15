# Bead: sase-180 — toobig splits must keep just \_lint-symvision green; agents must compare masked stages when it is red

[Bead Pages](../README.md) / sase-180

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0qz--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qz.md) · **Size:** medium
**Created:** 2026-09-24 13:21:29 EDT · **Closed:** 2026-09-25 00:42:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1dn][1] | Same masking mechanism: a red first symvision stage hides later stages |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dn/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** toobig split routine prompt (chezmoi-managed SASE config, outside this repo) + agent symvision triage behavior

A `toobig` routine split breaking symvision with cross-module privates has now happened six times (sase-13l, sase-10n, sase-zk, sase-17c, sase-17j, sase-17l). Each split moved `_`-prefixed helpers into sibling modules and imported them across files; symvision matches private names by name, so one split reddens stage 1 for the whole repo. A red stage 1 then hides stages 2 and 3, so in-progress epics land new unused symbols unseen for a day (this round: ~30 hidden symbols behind the three splits).

Repro: land any toobig split that imports a `_`-private across files, then run `just _lint-symvision` — stage 1 fails and stages 2/3 never print. Reveal them with the masked-stage probe from plan:202609/symvision_green_master.md Step 0.

Impact: every agent's `just check` stops before the test lane until someone does the full green-master sweep; epic regressions accumulate behind the red stage.

---

\## Bug

- **Location:** `toobig split routine prompt (chezmoi SASE config) + agent symvision triage`

Land a toobig split importing a _-private across files; just _lint-symvision fails stage 1 and hides stages 2/3 (see plan:202609/symvision_green_master.md Step 0 probe)

Every agent just check stops before tests; epic regressions accumulate unseen behind red stage 1. Sixth occurrence (sase-13l, sase-10n, sase-zk, sase-17c, sase-17j, sase-17l).

## Notes

[2026-09-25T04:42:00Z · sase-18f.land] Split-agent cause removed by b2137e84c + c77912a38 (sase-18f.7): src/sase/xprompts/split_file.md now forbids cross-module _private imports and facade re-exports of private names, keeps public import paths and monkeypatch targets, and requires just _lint-symvision, _lint-mypy and _lint-toobig individually plus sase tool run check before finishing (tests/test_xprompt_inline_code.py pins it). The 'agents must compare masked stages' half belongs to the E3 failure-triage epic sase-18j (opt-in stage continuation landed in eb6407355). Verified by the sase-18f land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-180: toobig splits must keep just _lint-symvision green; agents must compare masked stages when it is red [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rt][1] | Need the candidate report | 1 |
| read-by | [agent:0tb--1][2] | Need the masked-symvision-stage comparison procedure for this red-gate situation | 1 |
| read-by | [agent:research.2i.cld][3] | Evidence for E3/E4 epic scoping (masked stages, lint toolchain determinism, routing) | 1 |
| read-by | [agent:research.2i.final][4] | Lead E3/E4 research: check prerequisite/neighbor bead status and scope for landing criteria | 1 |
| read-by | [agent:sase-18f.7][5] | Check split-file follow-up bead status for phase close | 1 |
| read-by | [agent:sase-18f.land][6] | Plan says land/phase should close this; check status | 4 |
| read-by | [agent:sase-1d5.land][7] | Check whether symvision first-error-category masking is already tracked | 1 |
| read-by | [agent:toobig-8o.panel_spread.0][8] | Check whether this Symvision lint-stage task has the same stale epic-symbol root cause | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rt/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0tb.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.7/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1d5.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8o.panel_spread.0/README.md

<!-- sase:referenced-by:end -->
