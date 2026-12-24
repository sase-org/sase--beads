# Bead: sase-24k.1.1 — Bead pages and link checks understand other projects' beads

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.1` · **Size:** medium
**Created:** 2026-12-24 10:22:03 EST · **Closed:** 2026-12-24 11:17:08 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

page-links: in sase, link another project's bead to that project's page, and stop the link health check calling such links dangling.

## Notes

[2026-12-24T16:16:56Z · sase-24k.1.1] PROPOSED FOLLOW-UP: callers that use HostedLinkResolver.bead_url directly still link another project's bead to the current project — agents_sync/bead_links.py (agent pages), agents_sync/prompt_archive/preparation.py and bead_pages/links.py (commit footers, plan BEAD bullets) do not go through artifact_url, which now finds the owning project. Found by reading the code; no wrong published link was confirmed.

[2026-12-24T16:17:08Z · sase-24k.1.1] Bead links on generated pages now open the owning project's page (found from the ID prefix and the recorded beads remote, HEAD branch, one lookup per prefix); unknown, disabled, ambiguous or unhosted owners stay plain text. The link health check reads the owning project's store and skips beads it cannot check, including unknown prefixes. Verified on this project's real links: all 5269 local bead URLs unchanged, 170 foreign ones now point at bob-cli, dev and tailnet, one git call in total; dangling beads fell from 174 to 4, all missing sase beads. Not run to completion: the full 'sase artifact doctor' (over 110s); its bead check was run directly. New tests cover local, foreign, unknown prefix, unreadable store and byte-for-byte local pages. 'sase tool run check' passed (run 4b67a9c7d2a7f651cd920b8a6c35fe82). An earlier run failed only in symvision on a stale cached sase-bob clone, already tracked by sase-20b; opening sase-bob in the workspace cleared it.

## Dependencies

- **Blocks:** [sase-24k.1.3](sase-24k.1.3.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.1/README.md) | [sase-24k.1.1](sase-24k.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`37a0cc6`](https://github.com/sase-org/sase/commit/37a0cc6092d287a5d0512054a33c5702327b5109) | feat(bead): link another project's bead to its own page | [sase-24k.1.1](sase-24k.1.1.md) | 2026-12-24 11:18:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-24k.1.3][2] | Dependency phase notes on cross-project lookup | 1 |
| read-by | [agent:sase-24k.1.5][3] | Need prior phase outcome for snapshots phase | 1 |
| read-by | [agent:sase-24k.1.6][4] | Prior phase outcome for late-links phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->
