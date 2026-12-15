# Bead: sase-1gp — test\_distinct\_ace\_apps\_do\_not\_share\_session\_state fails under the full parallel lane, passes serially

[Bead Pages](../README.md) / sase-1gp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.land.md) · **Size:** large
**Created:** 2026-10-05 10:10:58 EDT · **Closed:** 2026-10-26 13:59:24 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_config_center_session.py::test_distinct_ace_apps_do_not_share_session_state`
- **Repro:** `sase tool run check (full-suite escalation)`

Found by the sase-1eq land agent on 2026-10-05 at sase 17c2907d3b. The test failed once in the governed `sase tool run check` full-suite escalation (ToolRun 51278da441aaf76a90201ed609b54b59: 52669 passed, 1 failed, ~14 min under xdist). Triage classified it KNOWN (witness 24bd1007f221e3d58b8ec4aa54dbd1a9), with no owning bead. A serial rerun of tests/ace/tui/test_config_center_session.py on the unchanged tree right afterward passed (5 passed). Observed fail rate is 1 of 2: it fails only under the loaded parallel lane and passes serially. The macro rename did not touch the config-center session code. Inspect the session-state sharing between distinct AceApp instances for process-global state that leaks across tests in the same xdist worker (compare the sase-ct/sase-j7 flake class).

## Notes

[2026-10-26T17:59:24Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Both retained failures (c659f938, e0556064 on 10-05) are FrontmatterPanel NoMatches '#frontmatter-raw', fixed by 69b492c278; 19 failures through 10-05 15:25Z, none since.

## +1 Evidence

> **+1** by `sase-1g4.land` · 2026-10-05 20:19:23 EDT
> **Observed since:** 2026-10-05 19:59:23 EDT
>
> Relayed by sase-1g4.land from sase-1g4.4 note #7 (2026-10-05): test_distinct_ace_apps_do_not_share_session_state failed once in the sase just-check full-suite lane alongside the test_prompt_tab_focus_steal failures, then passed in isolation on the same tree. The model-core phase did not touch config-center session code.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gp: test_distinct_ace_apps_do_not_share_session_state fails under the full parallel lane, passes serially [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:sase-1ou.1][4] | find fix commit for fixed-at | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
