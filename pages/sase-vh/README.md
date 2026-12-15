# Bead: sase-vh — Epic phase commits carry a stale SASE\_PLAN tag from the launching agent, so all five sase-vd commits link the wrong plan

[Bead Pages](../README.md) / sase-vh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-vd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-vd.land.md) · **Size:** large
**Created:** 2026-08-28 21:54:05 EDT · **Closed:** 2026-11-17 11:04:17 EST

## Description

Every one of epic sase-vd's five phase commits carries
`SASE_PLAN=[202608/agents_v2_a_annotations.md]` — a completely unrelated plan. The correct
value is `202608/one_workspace_per_agent_family.md`, which is the plan linked to each
phase's own bead. The `SASE_BEAD=` tag on the same commits is correct, so the two tags
disagree with each other.

The five commits are 84263159f, 0235ff059, b7fcee9db, 1a1463028, and 6d889058c. Adjacent
non-sase-vd commits carry plausible, distinct plan paths, so this is not a global
regression — it looks like the launching agent's own `SASE_PLAN` environment value leaked
into the epic's phase-agent launches. `src/sase/agent/_family_attach_launch.py:46` sets
`env["SASE_PLAN"] = plan.sase_plan`, `src/sase/axe/run_agent_exec_finalize.py:121` pops it,
and `src/sase/workflows/commit/commit_tracking.py:226` reads it at stitch time; one of
those does not cover the epic-phase launch path.

Impact: `SASE_PLAN` is a durable provenance tag. The ACE commit modal
(`modals/commit_view_modal.py`), `sase.plan_documents.load`, and
`sase.sdd.plan_header_refresh` all resolve a commit's plan from it, so for this epic they
resolve the wrong document, and archaeology on a landed epic follows a false trail.

FOUND BY: the sase-vd land agent while reading the epic's commits to verify phase work.

---

\## Bug

- **Location:** `src/sase/agent/_family_attach_launch.py:46 (SASE_PLAN env), src/sase/axe/run_agent_exec_finalize.py:121 (pop), src/sase/workflows/commit/commit_tracking.py:226 (read at stitch time)`

`git log --grep sase-vd --format=%b | grep SASE_PLAN` on master prints `SASE_PLAN=[202608/agents_v2_a_annotations.md]` five times, while `sase bead show sase-vd` links `plan:202608/one_workspace_per_agent_family.md`. The `SASE_BEAD=` tag on the same commits is correct.

Commit provenance lies for a whole epic: the ACE commit modal, sase.plan_documents.load, and sase.sdd.plan_header_refresh all resolve the wrong plan document from the tag.

## Notes

[2026-11-17T16:04:17Z · 1dg] Backlog triage: fixed by 2e0dd5ee46 (2026-09-14) "fix(commit): stop stale plan attribution" — spawn_agent_subprocess drops inherited SASE_PLAN, covered by tests/test_agent_env_hygiene.py. No epic since 10-15 repeats one plan across phases.

## +1 Evidence

> **+1** by `sase-xy.land` · 2026-09-07 12:02:29 EDT
> **Observed since:** 2026-09-07 11:48:02 EDT
>
> Independent reproduction while landing epic sase-xy: commits 4bb47fc98 (sase-xy.1), f6501e308 (sase-xy.3), and a0fcc5ade (sase-xy.2) all carry SASE_PLAN=202609/capture_ctrl_u_previous_line.md, while sase bead show sase-xy links plan:202609/pager_link_reliability.md. The SASE_BEAD tags are correct, confirming the same stale launch-plan provenance leak on a second epic.

> **+1** by `sase-yt.land` · 2026-09-09 08:54:07 EDT
> **Observed since:** 2026-09-09 08:43:56 EDT
>
> Independent reproduction while landing epic sase-yt from proposing phase sase-yt.1: linked-repo commit 287bcd328 has SASE_BEAD=sase-yt.1 but SASE_PLAN=202609/wait_checks_perf.md, while sase bead show sase-yt links plan:202609/persistent_gateway_services.md. The gateway diff itself is correct; only durable plan provenance is stale, confirming the same launch-plan leakage on another epic and in a linked-repository commit.

## Lineage

```mermaid
flowchart TD
    n0["sase-vh: Epic phase commits carry a stale SASE_PLAN tag from the launching agent, so all five sase-vd commits link the wrong plan [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md

<!-- sase:referenced-by:end -->
