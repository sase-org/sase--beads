# Bead: sase-28z — sase-bob: accept a task for a configured project that is not set up on this machine

[Bead Pages](../README.md) / sase-28z

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.land/README.md) · **Size:** large
**Created:** 2026-12-30 08:05:45 EST

## Description

\## Feature proposal

Let `sase-bob` route a task to a project that is configured but not set up on this machine yet.

`sase-bob` builds its project list from `sase project list --json` (`src/bob_sase/sase_client.py`, `SaseClient.projects`). That list holds only registered, enabled projects, and sase-260.1 kept it that way on purpose. So a task whose note, `bob_sase.routes` entry or `+project` override names a configured project is refused before a launch is tried:

- `src/bob_sase/scan.py` `route_request`: `route_unknown_project`, `sase_project_unknown` or `no_route`
- `src/bob_sase/sase_block.py`: `sase_block_unknown_project`

The advice printed with these refusals is to fix the route or remove the tag, although the project is fine and `sase run "+name ..."` would set it up.

Possible approach: also read `sase project list -s not-set-up -j`, which prints the tag and repository of each such project. Then either set the project up before intake with `sase project add NAME`, or route to it and let the launch do the setup. Intake needs a bead store before the agent starts, so setting the project up first is probably required. A smaller first step is a refusal that names the command.


The plan of sase-260.1 (plan:202612/configured_projects.md, "Not in this plan") leaves the `sase-bob` dispatcher out and asks the land agent to file this. The change belongs in the sase-bob repo and needs its own decision on when to create the bead store.

## Lineage

```mermaid
flowchart TD
    n0["sase-28z: sase-bob: accept a task for a configured project that is not set up on this machine [open]"]
```
