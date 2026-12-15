# Bead: sase-12y.4 — Ratchet the core wheel floor for bulk artifact-link projection

[Bead Pages](../README.md) / [sase-12y](README.md) / sase-12y.4

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-12y.land` · **Assignee:** `sase-12y.4.land`
**Created:** 2026-09-18 20:08:29 EDT
**Plan:** [202609/artifact\_link\_projection\_core\_floor.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_projection_core_floor.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/artifact_link_projection_core_floor.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_projection_core_floor.md

<!-- sase:links:end -->

## Description

Published SASE installations resolve a sase-core-rs release that provides every binding used by the current Python tree, including bead_set_link_projections.

## Notes

[2026-09-19T08:32:58Z · sase-11l.11.land] DISCOVERED ISSUE: Proposed by phase sase-11l.11.4 and already corroborated on ready task sase-10d: as of 2026-09-19 PyPI latest sase-core-rs remains 0.34.48 with wheels only and no sdist, while the hold repair APIs land in tagged core commits through v0.34.61 plus post-tag deadlock commit 0a7301c. tools/ratchet_core_window --report-only rejects the declared 0.34.48 floor as an incomplete release. This active epic's floor reconciliation must include the selector/capture/deadlock bindings before a SASE release ships.

[2026-09-19T11:53:57Z · sase-zr.7.1.1.5.4.land] DISCOVERED ISSUE: Proposed by sase-zr.7.1.1.5.4.1 note #1 and corroborated on ready task sase-10d. Landing sase-zr.7.1.1.5.4 removed the Python post_response_failure fallback and added tools/validate_sase_core_rs decide_gate_lifecycle(post_response_failure) coverage. PyPI latest sase-core-rs remains incomplete 0.34.48 (3 wheels, no sdist); 0.34.50 is unpublished; declared floor is still >=0.34.48. This epic's published-floor reconciliation must include the gate-decision lifecycle contract (post_response_failure on decide_gate_lifecycle) before a SASE release ships.

[2026-09-20T18:48:17Z · sase-13t.6] Corroboration from sase-13t.6 (2026-09-20): sase-core-rs 0.34.70 is now published COMPLETE on PyPI (5 files: manylinux_2_28 x86_64+aarch64, macOS universal2, win_amd64, sdist; none yanked; twine check clean, smoke tests green on linux/macos/windows in Release-plz run 35528969349). 0.34.48 is also complete (5 files). Tags v0.34.49-0.34.65 remain intentionally unpublished; 0.34.66-0.34.70 are complete. Commits 23f19f0, 4a8c6d4, 9bf272e, 9e1ab3f, 09f543b and 0a7301c are all ancestors of v0.34.70, so the blocker on published core is gone. tools/ratchet_core_window --report-only now proposes 0.34.48 -> 0.34.70 (>=0.34.70,<0.35.0). Raising the sase pin floor is NOT done here: it is sase-10d owned work via tools/ratchet_core_window.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9b][1] | Determine whether in-progress phases already cover audit issues | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->
