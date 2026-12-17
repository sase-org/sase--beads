# Bead: sase-1yx.4.1 — Bob loop epic 2 · #agent dispatch: one tag becomes one named, gated worker

[Bead Pages](../README.md) / [sase-1yx.4](sase-1yx.4.md) / sase-1yx.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.land`
**Created:** 2026-12-15 16:20:16 EST · **Closed:** 2026-12-16 10:10:27 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_epic2_dispatch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md

<!-- sase:links:end -->

## Description

#agent on an open Bob task in a dispatchable project becomes one anchored request, one draft bead, one claimed agent note and one "Launch <bead>?" gate; the chip tracks it truthfully; everything lands inert until rollout-2

## Notes

[2026-12-16T15:10:27Z · sase-1yx.4.1.land] Landed epic 2 (#agent dispatch), inert. VERIFIED: all 12 phases closed; every phase note read and addressed (no NO COMMIT notes); the epic's commits are on origin: bob-cli 0425f506, 3626fcb8, a53c7b6e and a2921b64; sase-bob ff8aa0a, 2a34d1f, 04717bb, d00414a, cbbaa35 and 17aa3b6; bob-plugins 7b276b9b and 3322fc54. Spot-read source against the reports: the writer pin, debug-only fault points (cfg(debug_assertions)), anchor/claim/refuse, default-off config with routine job enabled:false, the tick stages INTAKE/DRAFT/CLAIM/GATES/HARVEST, dispatch status/pause/resume, and the chip labels. The plan's governing decisions held: no sase or sase-core diffs, nothing installed, synced or enabled, checks run through sase tool run, display names only. CHECKS on current heads: bob-cli sase tool run check green (93eeda0d); sase-bob check green against source sase (666 passed, 96.34%); bob-plugins npm test and docs:check green (b1814c0e); just e2e crash suite 19/19 against a fresh debug bob from bob-cli 93eeda0d. INTEGRATION since the epic started: bob-cli snapshot reading copies live under .bob/, which the requests scan skips; req birth-minute fields are already stripped from requests snapshot reqs; sase commits since the start pass sase-bob's contract tests on master 9e7f0e4305. FIXED IN THIS LANDING: (a) sase-bob: harvest's per-name refresh of manual binds could credit a newer run of the same agent name to an older note, breaking the documented name+run match. It now skips (new tests prove both directions). (b) sase-bob: SaseAgents.lookup degrades to unavailable on a sase without the indexed lookup. (c) bob-cli docs: the agents.md#agent-chip table now matches chip-states, and the contract summary names refuse and dispatch claims (just docs-check passes). FOLLOW-UPS: per the plan's land-agent step 2 (File no beads; the umbrella land agent triages through /sase_new_task), all 38 DEV-CLOSE and PROPOSED FOLLOW-UP notes were copied verbatim to sase-1yx.4, plus a LANDER STATUS note marking the 7 already resolved and 1 partly resolved; none were filed here, to avoid double-filing. ROLLOUT MANIFEST written on sase-1yx.4, with chezmoi diffs dry-run on athena and not committed. No epic-symbol entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md) | [sase-1yx.4.1](sase-1yx.4.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@23fc15d`](https://github.com/bobs-org/sase-bob/commit/23fc15d58256698be84aee3f1b4c6ceaf54b8052) | fix(harvest): never credit another run of the same name to a manual-bind note | [sase-1yx.4.1](sase-1yx.4.1.md) | 2026-12-16 10:13:49 EST |
| sase--plans | [`sase--plans@8ad9312`](https://github.com/sase-org/sase--plans/commit/8ad9312e6ed128729a55c2a0d3646b13387a180e) | chore(plans): mark the Bob loop epic 2 dispatch plan done | [sase-1yx.4.1](sase-1yx.4.1.md) | 2026-12-16 10:15:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.10][1] | Check sibling phase statuses and notes for the launch-gate phase | 1 |
| read-by | [agent:sase-1yx.4.1.4][2] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.7][3] | Need parent epic decisions and phase status | 1 |
| read-by | [agent:sase-1yx.4.1.8][4] | Check sibling phase statuses and notes for bridge-draft context | 1 |
| read-by | [agent:sase-1yx.4.1.9][5] | Need epic decisions and sibling phase status | 1 |
| read-by | [agent:sase-1yx.4.1.land][6] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->
