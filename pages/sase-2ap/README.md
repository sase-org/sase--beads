# Bead: sase-2ap — sase-research-artifacts: run researchers under the researcher role once a sase release has %role

[Bead Pages](../README.md) / sase-2ap

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) · **Size:** small
**Created:** 2027-01-01 07:18:01 EST

## Description

Planned follow-up of epic `sase-29t.1` (Landing step 2 of `plan:202612/worker_role_requests.md`).

**Wait for a sase release that has `%role`.** It landed in a0d270c2b5, after v0.20.0. An older sase leaves `%role:researcher` in the prompt as plain text, and the plugin still supports `sase>=0.18.0`.

Once that release is on PyPI, in `sase-research-artifacts`:

1. Add `%role:researcher` to the macros that start a researcher: `#research` and the researcher segments of `#research_swarm`. Leave `#research/plan` alone, because `#plan` already makes its agent a planner. Two different role names stop a launch, so check every macro that can be combined with these.
2. Raise the `sase` floor in `pyproject.toml`, and the text about it in `AGENTS.md`.
3. Say in `docs/macros.md` that researchers run as `researcher`.

Nothing is broken today. Researchers count as `default`, both roles weigh 1, and both are told how to ask for the worker role. After this change, a project can set the weight and capacity of its researchers.

---

\## Feature proposal

Put %role:researcher in the plugin's researcher macros and raise its sase floor to the first release with %role.

It depends on a sase release that does not exist yet. Epic sase-29t.1 planned it as a follow-up.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ap: sase-research-artifacts: run researchers under the researcher role once a sase release has %role [open]"]
```
