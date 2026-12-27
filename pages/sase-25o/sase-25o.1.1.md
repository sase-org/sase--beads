# Bead: sase-25o.1.1 — Make the sase host independent of the prefix

[Bead Pages](../README.md) / [sase-25o.1](sase-25o.1.md) / sase-25o.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.md) · **Assignee:** `sase-25o.1.1` · **Size:** medium
**Created:** 2026-12-27 09:01:01 EST · **Closed:** 2026-12-27 11:01:37 EST
**Plan:** [202612/strip\_research\_clan\_prefix.md](https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md)

## Description

host: record the declared clan tribe on every member, stop counting a nested epic as swarm members, and let one bead ID move safely between a single worker, a new swarm, and an old `research.` swarm. Changes no names.

## Notes

[2026-12-27T16:01:25Z · sase-25o.1.1] PROPOSED FOLLOW-UP: Phone retries drop launch facts — retry_mobile_agent launches through launch_mobile_prompt -> launch_agents_from_cwd(prompt, origin="typed") with no segment env, so the retried agent loses launch_bead_id (canceling the bead then leaves it running; this gap predates the phase) and, since this phase, agent_clan_tribe. TUI retries, sase agent restart, automatic retries and the hijack start-over all hand both on; with_relaunched_launch_beads in src/sase/agent/relaunch_bead.py is the helper to reuse.

[2026-12-27T16:01:37Z · sase-25o.1.1] Host no longer depends on the research. prefix. (1) agent_clan_tribe is written on every member of a declaring launch, incl. pre-expanded bead-work and typed-plan launches, and kept through refresh, follow-up turns, retries, restarts and partial bead-work reruns; the effective tribe is unchanged. (2) _is_research_run goes by the launch tribe, prefix kept for history. (3) research_clan_status leaves nested epic agents out. (4) One bead ID moves between single worker, swarm and older research. swarm by exact launch-bead ownership; the wipe refuses any turn that was not listed. Every table row is tested, incl. real reservations on partial reruns and an untouched epic X.1. Docs updated in agent-clans.md and bead-work.md. No names changed. sase tool run check passed: run 8c0e54a6d10171bf46c82ac7eca8a387.

## Dependencies

- **Blocks:** [sase-25o.1.3](sase-25o.1.3.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25o.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.1/README.md) | [sase-25o.1.1](sase-25o.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`99426f9`](https://github.com/sase-org/sase/commit/99426f979afc55d6e0b2a19af7be5f7da612e57c) | feat(bead): stop relying on the research. prefix to recognize a swarm | [sase-25o.1.1](sase-25o.1.1.md) | 2026-12-27 11:03:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25o.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-25o.1.2][2] | See prior phase's state | 1 |
| read-by | [agent:sase-25o.1.3][3] | See what earlier phases landed | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.3/README.md

<!-- sase:referenced-by:end -->
