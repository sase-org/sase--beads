# Bead: sase-17e — Mechanical inline-vs-monitor routing in sase tool run: per-tool duration classes plus SASE\_PROVIDER\_SYNC\_CEILING\_SECONDS

[Bead Pages](../README.md) / sase-17e

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md) · **Size:** large
**Created:** 2026-09-23 19:20:52 EDT · **Closed:** 2026-09-29 18:43:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/tool_inline_routing.md][1] | Duration classes, the provider ceiling export, and the pre-start refusal in sase tool run. |
| related | [bead:sase-17g][2] | Alternative/complement to up-front mechanical routing |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/tool_inline_routing.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17g/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-177.4 (epic sase-177, Muse single-turn normalization; plan
plan:202609/muse_single_turn_normalization.md, "Follow-ups" item 1). The user deferred
this out of the epic during planning and asked for a post-landing `large` task.

Today routing a command to a monitor versus inline is a prompt rule only (the Muse
single-turn directive in src/sase/llm_provider/muse.py, /sase_monitor "Decide Before You
Start", and lint_and_test.md's list of known-long commands). Make it mechanical:

- Declare a duration class per tool catalog entry (`short`, `long`, `unbounded`).
- Provider adapters export `SASE_PROVIDER_SYNC_CEILING_SECONDS` (600 for Muse with
  muse_synchronous_shell on; see `_MUSE_SYNC_CEILING_SECONDS`).
- `sase tool run` refuses, before starting, a `long`/`unbounded` tool whose class floor
  exceeds the caller's ceiling, and prints the exact prepared-completion or `--next`
  monitor command to use instead (follows decisions:guarded-recipes).
- Use the ToolRun duration corpus for calibration, not as the gate.
- Crosses the sase-core boundary: Rust wire/API, binding, tests, and the
  sase-core-revision.txt pin.

---

\## Feature proposal

Proposed by phase sase-177.4 (epic sase-177, Muse single-turn normalization; plan
plan:202609/muse_single_turn_normalization.md, "Follow-ups" item 1). The user deferred
this out of the epic during planning and asked for a post-landing `large` task.

Today routing a command to a monitor versus inline is a prompt rule only (the Muse
single-turn directive in src/sase/llm_provider/muse.py, /sase_monitor "Decide Before You
Start", and lint_and_test.md's list of known-long commands). Make it mechanical:

- Declare a duration class per tool catalog entry (`short`, `long`, `unbounded`).
- Provider adapters export `SASE_PROVIDER_SYNC_CEILING_SECONDS` (600 for Muse with
  muse_synchronous_shell on; see `_MUSE_SYNC_CEILING_SECONDS`).
- `sase tool run` refuses, before starting, a `long`/`unbounded` tool whose class floor
  exceeds the caller's ceiling, and prints the exact prepared-completion or `--next`
  monitor command to use instead (follows decisions:guarded-recipes).
- Use the ToolRun duration corpus for calibration, not as the gate.
- Crosses the sase-core boundary: Rust wire/API, binding, tests, and the
  sase-core-revision.txt pin.


Epic sase-177 shipped the prompt-level and adapter-level fix; the plan explicitly lists this as a post-landing follow-up, not a phase.

## Notes

[2026-09-29T22:43:55Z · sase-1cp.land] sase-1cp landed this bead. Duration classes, the provider ceiling export, and the pre-start refusal are in tree: sase-core 17b072b is an ancestor of the pinned revision 1e51ff3c, check-full is long, and check/test/install/test-visual stay short. Digests are unchanged (check f0b2638a, check-full 62188d32, install 9c175b5d, test 2a8df7ac, test-visual 3593a442). Live smoke in a temp git project: SASE_PROVIDER_SYNC_CEILING_SECONDS=600 refused long tool slow before start (exit 2, no marker, no ToolRun); 1800 ran it (exit 0, marker written, run f480aa864669fd4a42695e98cfc1d271). check stays short by design. This lander's ceiling variable is unset.

## Lineage

```mermaid
flowchart TD
    n0["sase-17e: Mechanical inline-vs-monitor routing in sase tool run: per-tool duration classes plus SASE_PROVIDER_SYNC_CEILING_SECONDS [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.cld][1] | Evidence for E3/E4 epic scoping (lint toolchain determinism, routing, adoption) | 1 |
| read-by | [agent:research.2i.final][2] | Lead E3/E4 research: check prerequisite/neighbor bead status and scope for landing criteria | 1 |
| read-by | [agent:research.2i.mus][3] | Research E3/E4: check routing bead overlap with E4 cheap-inline | 1 |
| read-by | [agent:research.2t.cld][4] | Research: TUI integration of sase tool; need related open follow-up beads | 1 |
| read-by | [agent:research.9.cld][5] | Understand %proc/tool related open work for %proc->%tool research | 1 |
| read-by | [agent:research.q.cld][6] | Check whether sase-17e covers E6's inline-vs-handoff routing value | 1 |
| read-by | [agent:research.q.final][7] | Verify reactive-routing alternative to E6 (provider sync ceiling) proposed by researchers | 1 |
| read-by | [agent:research.q.mus][8] | E6-lite mechanical routing scope check | 2 |
| read-by | [agent:sase-1cp.land][9] | Need whether sase-17e is still open and what closing it requires | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.final/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.mus/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cp.land/README.md

<!-- sase:referenced-by:end -->
