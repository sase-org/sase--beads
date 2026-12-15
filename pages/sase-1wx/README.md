# Bead: sase-1wx — agents-tab.md says revive purges the dismissed bundle; code and other docs preserve it

[Bead Pages](../README.md) / sase-1wx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1wv.land` · **Size:** small
**Created:** 2026-12-08 20:37:13 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wy][1] | Both from sase-1wv.8's revive audit: docs drift on bundle preservation vs missing refusal events in the same revive path |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wy/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `docs/reference/tui/agents-tab.md (dismissed-projection paragraph)`

`docs/reference/tui/agents-tab.md` (dismissed-projection paragraph, ~line 355-359, written in d8b361b7d7 from an older 2026-06 fix) says "Reviving an agent now purges its dismissed bundle, so a revived agent stays visible." That contradicts `docs/reference/tui/agent-statuses.md` (Agent Revival) and `docs/reference/agent-revive-log.md`, which say revive keeps the bundle as historical recovery data. The code agrees with them: `_do_revive_agent(s)` in `src/sase/ace/tui/actions/agents/_revive_execution.py` calls `mark_bundles_revived_by_suffixes`, whose docstring in `src/sase/ace/dismissed_agents_bundles.py` says it marks "dismissed bundles locally visible without mutating archive bytes" (behavior from b1c108fd79, sase-w2.7, 2026-09-04).

Reproduce on master 4cb2ec9d0c: `grep -n purges docs/reference/tui/agents-tab.md` and compare with `grep -n -A6 "def mark_bundles_revived_by_suffixes" src/sase/ace/dismissed_agents_bundles.py`.

Fix: rewrite that paragraph to match the preserve-and-mark-visible behavior, and re-check whether its warning that plain `sase agent index gc` re-hides revived agents (repair with `-r`) still applies once bundles are marked visible in the summary index. Docs-only unless that re-check finds a real gc bug.

Proposed by sase-1wv.8 (PROPOSED FOLLOW-UP #1, 2026-12-08) while writing the blog's restore disclaimer; triaged by sase-1wv.land.


The Agents-tab reference gives the wrong mental model of revive (bundle destroyed versus preserved), which matters for anyone recovering archived agents or writing restore disclaimers. Low severity, docs only.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wx: agents-tab.md says revive purges the dismissed bundle; code and other docs preserve it [ready]"]
```
