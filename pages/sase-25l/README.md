# Bead: sase-25l — sase skill init from a workspace venv deletes skills that come from plugins it lacks

[Bead Pages](../README.md) / sase-25l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** medium
**Created:** 2026-12-27 03:55:39 EST

## Description

Found by the `sase-259.1` land agent while deploying the `sase_gate` skill on 2026-12-27.

`sase skill init` treats every managed skill it did not render as retired and deletes it. A SASE workspace `.venv` has no optional plugins, so skills that come from those plugins look retired there. The generated-skills memory note says to deploy from a clean, merged tree, and for an agent the obvious way to do that is the workspace's own `.venv/bin/sase`.

`bob_claim` comes from sase-bob and `sase_spotify` from sase-spotify. `mermaid_diagrams` comes from sase-research-artifacts, but the published 0.2.0 that a workspace installs does not ship it yet.

Fix direction: record in `.sase-skills-manifest.json` which package each skill came from, and only retire a skill when that package is installed and no longer ships it. Otherwise keep the file and print a notice. See `plan_skill_manifest_ownership` and `_reconcile_managed_files` in `src/sase/main/_init_skills_manifest.py`.

---

\## Bug

- **Location:** `src/sase/main/_init_skills_manifest.py:plan_skill_manifest_ownership`

In a sase workspace with a `.venv` from `just install-venv`, run `.venv/bin/sase skill init --dry-run`. On aaf7844031 it printed 21 `delete:` lines: `bob_claim`, `mermaid_diagrams` and `sase_spotify` for each of seven providers. The same source run with the global install's plugins printed none.


A deploy from such a workspace would remove working skills for every provider, commit and push that to the dotfiles repo, and delete the live files.

## Lineage

```mermaid
flowchart TD
    n0["sase-25l: sase skill init from a workspace venv deletes skills that come from plugins it lacks [open]"]
```
