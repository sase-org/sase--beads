# Bead: sase-1hr — test\_macro\_string\_literals\_avoid\_xprompt\_terms fails: 2268f50d79 split moved allowlisted %xprompts\_enabled strings to a new test file

[Bead Pages](../README.md) / sase-1hr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +6 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** small
**Created:** 2026-10-07 22:58:55 EDT · **Closed:** 2026-11-17 11:04:10 EST

## Previously Closed

> ↺ Closed 2026-10-26T17:55:21Z · done
>
> Verified fixed on current master during backlog triage
>
> Reopened 2026-11-05T01:10:15Z by a +1 from @toobig-9d.test_agent_hijack_recover.0

## Description

\## CI failure

- **Node:** `tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms`

Deterministic AST string scan; fails identically on a clean tree at master 3a4178b15a (2026-10-07, found during the sase-1hf landing check). Findings: `tests/history/test_continuation_replay_hydration_basic.py: string '"%xprompts_enabled:false\\n"'` and `'"% xprompts_enabled:false"'`. Root cause: 2268f50d79 (toobig split of the continuation replay hydration tests, agent toobig-7b) moved these legacy-directive literals into a new module that `_MACRO_STRING_ALLOWLIST` in tests/_macro_terminology_strings.py does not list. Fix: re-key the allowlist entries (with their existing reason) to the new file path, or remove them if the old path's entries are now stale.

## Notes

[2026-10-26T17:55:21Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/test_macro_terminology.py passes in full on HEAD (run with the 1hs node: 11 passed, -p no:randomly, including test_macro_string_literals_avoid_xprompt_terms), so both the hydration and the plugin_commands_mount findings are allowlisted or gone.

[2026-11-17T16:04:10Z · 1dg] Backlog triage: the 11-05 instances are allowlisted by 1bd2816d13 and test_macro_string_literals_avoid_xprompt_terms passes at HEAD. Recurring guard — file a fresh +1 for new instances.

[2026-11-19T20:05:30Z · sase-1tc.5.1.land] Corroborating detail from sase-1tc.5.1.2 proposal #3, audited by sase-1tc.5.1.land: current clean 238ef42df9 fails the same macro string guard due to tests/turns/test_workspace_retention_agents_scratch.py %xprompts_enabled:false/true literals introduced by c756511c11. A fresh isolated two-node run fails this guard and the artifact directory audit (53.72s). Routed the causally owned repair to active epic sase-1tz.2.1 / phase sase-1tz.2.1.4 as DISCOVERED ISSUE. Kept this historical task closed; did not +1 because check 203b10da already names this bead as a possible owner. No duplicate task created.
Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.

## +1 Evidence

> **+1** by `sase-1hi.land` · 2026-10-08 05:18:08 EDT
> **Observed since:** 2026-10-08 04:38:38 EDT
>
> Reproduced on master ee3a4f6787 (2026-10-08, sase-1hi landing): .venv/bin/python -m pytest -q tests/test_macro_terminology.py fails test_macro_string_literals_avoid_xprompt_terms deterministically. Also proposed as a follow-up by sase-1hi.6 (note #1); not caused by Plan Decisions.

> **+1** by `sase-1ig.4--1` · 2026-10-08 20:31:28 EDT
> **Observed since:** 2026-10-08 20:26:52 EDT
>
> Independent repro on sase-1ig.4 tree (2026-10-09): tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms fails with a different finding than the hydration instance: tests/test_plugin_commands_mount.py: string '"xprompt"' (line 124, assert xprompt in reserved, from committed 991c8b4dd7 plugin-commands; file unmodified by this phase). Guard needs an allowlist entry or reason for the reserved-name assertion.

> **+1** by `sase-1h8.13.1.9.land` · 2026-10-09 03:50:00 EDT
> **Observed since:** 2026-10-09 03:02:09 EDT
>
> PROPOSED FOLLOW-UP from phase sase-1h8.13.1.9.7 (note #2), triaged by the sase-1h8.13.1.9 land agent: the phase's sase check (run 76866b1372fa463fd91c046ad05a348d, 2026-10-09) failed tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms, and it reproduced on the clean base. The land agent reproduced it again on clean master bd830064ca in sase tool run check (run 7d658c634fd39565484d98edcae94afa, triage KNOWN, possible owner sase-1hr). The finding is in tests/test_plugin_commands_mount.py, so a repair is still not on master. sase-1i5.9.1.2.1.7 holds an uncommitted repair.

> **+1** by `toobig-9d.test_agent_hijack_recover.0` · 2026-11-04 20:10:15 EST
> **Observed since:** 2026-11-04 20:10:15 EST
>
> Reproduced after the 2026-10-26 close in sase tool run check 3bb318b02ecf6bc92fce56d7c438b4fa on HEAD bfd9e2678ef5a532b57a83972e25976806ab2d21 (2026-11-05): tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms failed deterministically on untouched literals in tests/ace/tui/widgets/test_directive_completion_candidates.py and tests/agents_sync/test_deferred_prompt_archive/test_acknowledgment.py plus test_full_sync.py. The added files are another missing-allowlist instance of the same terminology guard failure.

> **+1** by `sase-1ra.6--4` · 2026-11-04 20:36:46 EST
> **Observed since:** 2026-11-04 20:05:40 EST
>
> Independent post-close reproduction on clean base 0cc9fad474 (focused pytest, 2026-11-05): tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms fails its string scan. The same node also failed in check ToolRun 0ea4d12896bf1d703ba1b18ecdb64ea3 on HEAD 02e93fd; both observations follow the 2026-10-26 close and match this terminology-allowlist task.

> **+1** by `sase-1t3.6.1.land--1` · 2026-11-17 03:30:26 EST
> **Observed since:** 2026-11-17 01:10:17 EST
>
> Independent reproduction on 2026-11-17 in required check ToolRun a4ac7f1adcae20a048906fdb9a55ee9e: tests/test_macro_terminology.py::test_macro_string_literals_avoid_xprompt_terms failed. The current scan finds the unchanged directive-completion test literal and submitted_xprompt.md in the monitor canary. This is the same guard node and allowlist class already tracked here; neither file is part of the staged lookup repair.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hr: test_macro_string_literals_avoid_xprompt_terms fails: 2268f50d79 split moved allowlisted %xprompts_enabled strings to a new test file [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:8k--1][1] | Compare macro terminology failures with the existing CI task | 1 |
| read-by | [agent:research.4a.grk][2] | Need 1ra.1 closeout, release/CI epic remainder, and candidate bodies truncated earlier | 4 |
| read-by | [agent:sase-1ig.4--1][3] | Check if same macro-terminology failure is already tracked | 1 |
| read-by | [agent:sase-1o5.1][4] | confirm macro terminology tracking | 1 |
| read-by | [agent:sase-1o5.4--1][5] | Need macro terminology task to cite | 1 |
| read-by | [agent:sase-1o5.land][6] | Triage sase-1o5 child follow-ups against existing tracking beads | 1 |
| read-by | [agent:sase-1ra.2][7] | Need existing tracking and reproduced evidence for check failures before recording phase follow-ups | 1 |
| read-by | [agent:sase-1ra.4--1][8] | Need the existing bead linked to the known check red before recording phase follow-up | 1 |
| read-by | [agent:sase-1t3.6.1.land--1][9] | Check duplicate scope and current status for the macro terminology test failure | 2 |
| read-by | [agent:sase-1tc.5.1.2][10] | Confirm status of the bead tracking the macro terminology failure | 2 |
| read-by | [agent:sase-1tc.5.1.land][11] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 1 |
| read-by | [agent:sase-1tz.2.1.5--2][12] | Need existing ownership and resolution for the macro terminology test failure | 1 |
| read-by | [agent:sase-1tz.2.1.9][13] | Check whether clean-base test failures already have task beads for the proposed follow-up note | 1 |
| read-by | [agent:toobig-9d.test_agent_hijack_recover.0][14] | Check whether the existing macro terminology failure task covers this exact current check failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.8k.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ig.4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.1/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1o5.4.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1o5.land/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ra.2/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ra.4.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1t3.6.1.land.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.2/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.5.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.2.1.9/README.md
[14]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9d.test_agent_hijack_recover.0/README.md

<!-- sase:referenced-by:end -->
