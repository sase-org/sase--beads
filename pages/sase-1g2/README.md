# Bead: sase-1g2 — test\_agents\_row\_fit\_shares\_density\_between\_gauge\_and\_bar times out waiting for agent-info-row width

[Bead Pages](../README.md) / sase-1g2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.50--7` · **Size:** large
**Created:** 2026-10-04 14:17:27 EDT · **Closed:** 2026-10-26 13:59:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1kq][1] | Both touch launch_context_bar.py, but this task is deterministic Artifacts spacer sizing while sase-1g2 tracks an Agents-row layout flake. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kq/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_launch_context_bar.py::test_agents_row_fit_shares_density_between_gauge_and_bar`
- **Repro:** `.venv/bin/pytest tests/ace/tui/test_launch_context_bar.py::test_agents_row_fit_shares_density_between_gauge_and_bar -q --tb=line`

`wait_for()` times out after 5.0s because `#agent-info-row.region.width` never becomes > 0.

Observed on 2026-10-04 during restart-wait verification (tool run `980bb79cc98e69e3cefab0bcdfcfe062`, full parallel `just check` after `core-identity-changed` escalation) and again in isolation on the same tree:

- Full parallel check: FAIL (timeout)
- Isolation run 1: FAIL (timeout, 9.1s call)
- Isolation run 2–4 with the restart-wait diff: PASS, FAIL, PASS (fail rate 1/3 in that batch)
- Clean `origin/master` isolation: PASS once

The restart-wait diff does not touch `launch_context_bar` or `AgentInfoRow`. Passing and failing runs share an unchanged tree, so this is intermittent layout/settle rather than a product regression.

---

\## Flake report

- **Test:** `tests/ace/tui/test_launch_context_bar.py::test_agents_row_fit_shares_density_between_gauge_and_bar`
- **Repro:** `.venv/bin/pytest tests/ace/tui/test_launch_context_bar.py::test_agents_row_fit_shares_density_between_gauge_and_bar -q --tb=line`

Full parallel just check failed with wait_for timeout (row.region.width never > 0). Isolation on the same tree: fail, then pass/fail/pass (1/3). Clean origin/master isolation passed once. Restart-wait diff does not touch launch_context_bar.

## Notes

[2026-10-26T17:59:11Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 988adae067 (2026-10-09, sase-1io.4) seeds one agent so the onboarding card no longer hides #agent-info-row (display none, width 0), explaining the 3/3 isolated failures of 10-08; last failure 10-09 03:31Z.

## +1 Evidence

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 23:23:33 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Reproduced under 'sase tool run check' run 4c482e611c702f4e57eb3c29b94e3444 at master 404b0e2ac2 (escalated full lane, 14 workers, load ~20) by the sase-1eq.5.1 land agent, which changed only the terminology-guard allowlist. This time the node failed with textual.css.query.NoMatches '#frontmatter-raw' on FrontmatterPanel (the sase-1fy stack), not the agent-info-row width timeout. An isolation rerun on the same tree passed. The node evidently flakes through both the layout-settle and FrontmatterPanel.on_mount paths.

> **+1** by `sase-1h7.land` · 2026-10-08 01:18:17 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> sase-1h7 landing (master 1964a5f01f, 2026-10-08): test_agents_row_fit_shares_density_between_gauge_and_bar failed in the full lane and in 3/3 isolated runs (2 with the landing diff, 1 on the clean tree with it stashed), so it now looks deterministic rather than load-only. Also proposed by sase-1h7.9 note #3 (launch_context_bar, identical on clean base).

## Lineage

```mermaid
flowchart TD
    n0["sase-1g2: test_agents_row_fit_shares_density_between_gauge_and_bar times out waiting for agent-info-row width [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Check whether launch-context-bar NoMatches failure in sase-1eq.5.1 land check duplicates this flake | 1 |
| read-by | [agent:sase-1fs.land][2] | Need whether follow-ups are already tracked and still open | 1 |
| read-by | [agent:sase-1ou.1][3] | find fix commit for fixed-at | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->
