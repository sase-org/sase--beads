# Bead: sase-24d — Patch keys b, M, C and Y still run on the Agents tab and act on an unrelated Patch

[Bead Pages](../README.md) / sase-24d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24c.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.sase-24c.cld/README.md) · **Size:** small
**Created:** 2026-12-23 19:08:10 EST

## Description

\## Bug

- **Location:** `src/sase/ace/tui/_app_action_availability_agents.py (check_agents_availability)`

In an isolated app (temporary `HOME` and `SASE_HOME`), open `AcePage(initial_tab="agents")`, replace `action_rebase`, `action_mail`, `action_checkout` and `action_sync` with stubs, and press `b`, `M`, `C`, `Y`. All four actions run while `current_tab` stays `agents`.

`check_app_action` in `src/sase/ace/tui/_app_action_availability.py` returns the default (allowed) for these four actions on the Agents tab, because neither `check_agents_availability` nor `check_artifacts_availability` names them. The command palette is not affected: its metadata limits rebase to Patches.

Suggested fix: make the four actions available only on the Artifacts tab's Patches pane, with a test that presses each key on the Agents and Services tabs.


On the Agents tab `current_idx` counts agent rows, but these actions read `self.patches[self.current_idx]`. A stray key therefore acts on an unrelated Patch. From reading the code, `Y` starts a sync with no confirmation, `C` checks out in the primary workspace, `M` claims a workspace and then asks y/n, and `b` opens a parent picker. When the row number is past the end of the Patch list, `Y` and `C` raise IndexError. The Services tab was not tested.

## Lineage

```mermaid
flowchart TD
    n0["sase-24d: Patch keys b, M, C and Y still run on the Agents tab and act on an unrelated Patch [open]"]
```
