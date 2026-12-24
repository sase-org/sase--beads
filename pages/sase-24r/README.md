# Bead: sase-24r — Agent pages, archived prompts and commit footers link another project's bead to the wrong repository

[Bead Pages](../README.md) / sase-24r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-24k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 17:02:56 EST

## Description

Proposed by phase `sase-24k.1.1` (note 1) and reproduced by the `sase-24k.1` land agent on
sase d7f11000ec. That epic did not cause it: it made `artifact_url` find the project that
owns a bead, and these callers never went through `artifact_url`.

`HostedLinkResolver.bead_url` always builds a URL in the current project's beads
repository. Three publishers call it directly, so another project's bead gets a link to a
page that does not exist:

- `src/sase/agents_sync/bead_links.py` `_resolve_links`: a run's bead and epic on agent
  pages.
- `src/sase/agents_sync/prompt_archive/preparation.py`: bead references in archived
  prompts. The locator names the project, and the code drops it (`_project`).
- `src/sase/bead_pages/links.py` `resolve_bead_commit_tag`: the `SASE_BEAD` commit footer.

`resolve_bead_page_target` in that last file calls it too, but it drops IDs the local store
does not hold, so it shows plain text instead of a wrong link.

Fix: use the owner lookup that `HostedArtifactLinks._bead_url` already has
(`src/sase/sdd/hosted_artifact_links.py`), for example by calling
`artifact_url(f"bead:{id}")`. An ID with no known owner should stay plain text. Links to
the project's own beads must not change.

---

\## Bug

- **Location:** `src/sase/agents_sync/bead_links.py, src/sase/agents_sync/prompt_archive/preparation.py, src/sase/bead_pages/links.py`

Build hosted_link_resolver for the sase project. bead_url('bob-cli-15m') gives sase-org/sase--beads/.../pages/bob-cli-15m/README.md, which does not exist, while artifact_url('bead:bob-cli-15m') gives the right bobs-org/bob-cli--beads page. _resolve_links and resolve_bead_commit_tag return the wrong one.

Published agent pages, prompts and commit footers can carry dead links when an agent works on or cites another project's bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-24r: Agent pages, archived prompts and commit footers link another project's bead to the wrong repository [open]"]
```
