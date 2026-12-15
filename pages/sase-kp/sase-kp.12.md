# Bead: sase-kp.12 — End-to-end monitor exercises

[Bead Pages](../README.md) / [sase-kp](README.md) / sase-kp.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yy](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.yy/README.md) · **Assignee:** `sase-kp.12` · **Size:** xsmall
**Created:** 2026-08-12 17:30:42 EDT · **Closed:** 2026-08-13 07:37:15 EDT
**Plan:** [202608/sase\_monitor.md](https://github.com/sase-org/sase--plans/blob/main/202608/sase_monitor.md)

## Description

smoke: launch real agents that exercise the sleep, timeout, stop, and follow-up monitor paths and report what the surfaces actually showed.

## Notes

[2026-08-13T11:35:57Z · sase-kp.12] PROPOSED FOLLOW-UP: Fix monitor starter/follow-up indexing after handoff — smoke runs left starter rows such as smoke-fail--0/smoke-timeout--0 displayed as MONITORING/Running and is_monitor=true in `sase agent list --all` even though direct `sase agent show` and done.json showed completed handoff state.

[2026-08-13T11:36:11Z · sase-kp.12] PROPOSED FOLLOW-UP: Fix monitor workspace display/claim metadata — monitor rows for in-workspace commands reported workspace_num=0 while cwd pointed at the agent workspace, contrary to the design expectation that in-workspace monitors hold and display the same workspace.

[2026-08-13T11:36:23Z · sase-kp.12] PROPOSED FOLLOW-UP: Hide or clarify timeout SIGTERM exit code — timeout monitors correctly bucketed Failed and launched follow-up, but list/show displayed exit_code=-15 alongside timeout, which reads like a command exit instead of timeout enforcement.

[2026-08-13T11:36:35Z · sase-kp.12] PROPOSED FOLLOW-UP: Add a safe epic-approval smoke harness — no EPIC APPROVED/EPIC CREATED monitor appeared in current monitor history, and this phase could not create a fresh epic/bead under the no-create-beads instruction.

[2026-08-13T11:36:47Z · sase-kp.12] PROPOSED FOLLOW-UP: Render monitor project names in CLI JSON — `sase monitor list --format json` returned project_name=gh_sase-org__sase instead of the display name sase, violating the project-name user-facing rule.

[2026-08-13T11:37:15Z · sase-kp.12] Verified monitor smoke paths with real launched agents: sleep completed and launched follow-up with #fork breakdown; failing command captured boom, exit 3, Failed bucket, and follow-up; timeout killed sleep 120 at 10s, marked timeout/Failed, process gone, and follow-up said command did not finish; stop marked stopped/Done, killed process, released workspace 14, and did not launch smoke-stop--1; list/show worked in rich table, markdown, JSON, output-only, and follow modes. Recorded PROPOSED FOLLOW-UP notes for observed indexing/workspace/project-name/timeout-exit/epic-smoke gaps.

## Dependencies

- **Depends on:** [sase-kp.11](sase-kp.11.md) ✓ · ⧖ 2026-08-12
- **Depends on:** [sase-kp.8](sase-kp.8.md) ✓ · ⧖ 2026-08-12
- **Depends on:** [sase-kp.9](sase-kp.9.md) ✓ · ⧖ 2026-08-12

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:114--code][1] | Check whether monitor end-to-end fixes own signal-handler workspace claim release | 1 |
| read-by | [agent:13o--4][2] | Check whether the active monitor epic owns the failing supervisor exercise | 1 |
| read-by | [agent:159--1][3] | Assess whether monitor end-to-end lifecycle testing owns the repeated supervisor startup failures | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.114.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.13o.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md

<!-- sase:referenced-by:end -->
