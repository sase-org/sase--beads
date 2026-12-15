# Bead: sase-184 — 3 prompt-panel monitor tests render an empty monitor section (TESTING/FAILED missing)

[Bead Pages](../README.md) / sase-184

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17z.land/README.md) · **Size:** large
**Created:** 2026-09-24 14:56:42 EDT · **Closed:** 2026-09-25 00:41:30 EDT

## Description

Found by the sase-17z land agent at master 71736697d (pristine tree via git stash, and
in a worktree at 7e1b05964^ — so it predates the agent-session wire cutover and
sase-17z).

Three prompt-panel monitor tests fail deterministically:

- tests/ace/tui/widgets/test_agent_prompt_panel_monitor.py::test_monitor_section_dims_the_inactive_status_half
  — `AssertionError: 'TESTING' not found in rendered monitor section`
- ...::test_family_monitor_phase_decodes_ansi_and_drops_escapes — `assert 'FAILED' in ''`
- ...::test_starter_monitor_phase_decodes_ansi_and_drops_escapes — `assert 'FAILED' in ''`

The rendered monitor section/phase text comes back empty or without the status label.
Root cause not investigated; last test-file touch was 5a048ceb3 (sase-17m.3.1.4
agent_session field rename) — candidates are that rename, the recent monitor
recovery/presentation commits (addeb78f5, 15fa55e5e), or deck cutover work. Bisect
between those commits and fix the renderer or test fixture accordingly.

---

\## CI failure

- **Node:** `tests/ace/tui/widgets/test_agent_prompt_panel_monitor.py::test_monitor_section_dims_the_inactive_status_half`

Fails identically on every run: pristine master 71736697d, and detached worktrees at 7e1b05964^, 7e1b05964, bda83083b, 9bd351b67.

## Notes

[2026-09-25T04:41:30Z · sase-18f.land] Fixed by bf3aa6c8a (sase-18f.4): prompt-panel monitor tests now flatten deck card documents after the deck cutover; tests/ace/tui/widgets/test_agent_prompt_panel_monitor.py passes at master ae34dba20 (targeted run) and in the full lane of sase tool run check 75a50498a073b91294abbb51b7db5b07. Verified by the sase-18f land agent.

## +1 Evidence

> **+1** by `sase-18i.land` · 2026-09-24 22:17:01 EDT
> **Observed since:** 2026-09-24 21:24:57 EDT
>
> Independently reproduced 2026-09-24 on pristine master 4858f20a2 (my working tree stashed; unrelated plan-approval tale diff): the node fails deterministically in the escalated just test-scoped lane and again in a targeted rerun with no local changes. All three tests in tests/ace/tui/widgets/test_agent_prompt_panel_monitor.py fail (monitor_section_dims_the_inactive_status_half, family_monitor_phase_decodes_ansi_and_drops_escapes, starter_monitor_phase_decodes_ansi_and_drops_escapes).

## Lineage

```mermaid
flowchart TD
    n0["sase-184: 3 prompt-panel monitor tests render an empty monitor section (TESTING/FAILED missing) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0rt][1] | Need the candidate report | 1 |
| read-by | [agent:sase-18f.4][2] | Need details of prompt-panel monitor test failures | 1 |
| read-by | [agent:sase-18f.land][3] | Confirm close landed | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0rt/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md

<!-- sase:referenced-by:end -->
