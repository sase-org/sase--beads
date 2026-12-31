# Bead: sase-29f.1 — Make \`,x\` relaunches fast without rereading the whole agent archive

[Bead Pages](../README.md) / [sase-29f](README.md) / sase-29f.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29f--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29f.md) · **Assignee:** `sase-29f.1.land`
**Created:** 2026-12-30 20:23:33 EST
**Plan:** [202612/fast\_relaunch.md](https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/fast_relaunch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/fast_relaunch.md

<!-- sase:links:end -->

## Description

On athena, a `,x` cleanup finishes in under 10 s (today 59 to 199 s). The relaunch after it starts in under 30 s alone and under 60 s with four at once (today 188 to 1127 s). Every rule that protects names, running agents and unfinished work stays as it is.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29f.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.land/README.md) | [sase-29f.1](sase-29f.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29f.1.3][1] | Need decisions and published core interfaces for the bridge phase | 1 |
| read-by | [agent:sase-29f.1.4][2] | Need epic decisions and sibling phase notes | 1 |
| read-by | [agent:sase-29f.1.5][3] | Need epic decisions and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29f.1.5/README.md

<!-- sase:referenced-by:end -->
