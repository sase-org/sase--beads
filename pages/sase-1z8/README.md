# Bead: sase-1z8 — apollo's yogi-interview bead store still has the generic beads prefix and minted beads-1, whose agent names collide with dev's old lineage names

[Bead Pages](../README.md) / sase-1z8

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tailnet-34.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.tailnet-34.land/README.md) · **Size:** large
**Created:** 2026-12-15 22:56:46 EST

## Description

\## Bug

- **Location:** `apollo:~/.sase/projects/gh_bbugyi200__yogi-interview/repos/beads/config.json (issue_prefix beads)`

On apollo, `~/.sase/projects/gh_bbugyi200__yogi-interview/repos/beads/config.json` is `{"issue_prefix": "beads", "next_counter": 2, "owner": ""}`, rechecked 2026-12-15 by the tailnet-34 land agent. So that store minted `beads-1`, the same generic prefix the dev store had before tailnet-34.2 renamed it.

tailnet-34.2 (PROPOSED FOLLOW-UP note #2) also found agent identities derived from it on apollo: 24 dismissed bundles, 26 name-registry entries, 21 chats, and 1 clan for agents named `beads-1.x` (2026-11-30). The dev rename deliberately left them alone. sase commit 6fddea8e51 stops new stores from minting `beads`, but it does not repair existing stores.


`beads-1.x` agent names on apollo are homonyms of dev's former lineage names. A store with the generic prefix also collides with any other legacy `beads` store in bead-ID routing and in name-based agent or chat lookups.

Remediation has two parts:

1. Decide whether yogi-interview's lineage and agent identities need the same rename as dev's. Use `plan:202612/dev_beads_lineage_rename_v2.md` and tailnet-34.2's notes as the template.
2. Have `sase bead doctor` or `sase doctor` flag any store whose `issue_prefix` is still the generic `beads`, so the next one is caught without a manual audit.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z8: apollo's yogi-interview bead store still has the generic beads prefix and minted beads-1, whose agent names collide with dev's old lineage names [open]"]
```
