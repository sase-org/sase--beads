# Bead: sase-264.1 — Ship sase 0.20.0 from a frozen commit, then script the release train

[Bead Pages](../README.md) / [sase-264](README.md) / sase-264.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-264.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-264.plan.md) · **Assignee:** `sase-264.1.land`
**Created:** 2026-12-27 19:04:19 EST
**Plan:** [202612/release\_train\_frozen\_commit.md](https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/release_train_frozen_commit.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/release_train_frozen_commit.md

<!-- sase:links:end -->

## Description

sase 0.20.0 (or 0.20.1 if 0.20.0 burns) is on PyPI with proof attached to sase-264, and `tools/release_cut` can repeat the same frozen-commit release.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-264.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-264.1.land/README.md) | [sase-264.1](sase-264.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26h.cld][1] | Release recurring task depends on the train | 1 |
| read-by | [agent:sase-26h.final][2] | Context for the standing-task consolidated report | 1 |
| read-by | [agent:sase-26h.gem][3] | Check current phase statuses of sase-264.1 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.final/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26h.gem/README.md

<!-- sase:referenced-by:end -->
