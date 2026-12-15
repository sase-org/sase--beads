# Bead: sase-ni — Stabilize Vim normal-key containment tests under the full parallel lane

[Bead Pages](../README.md) / sase-ni

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-n4.land.md) · **Size:** large
**Created:** 2026-08-16 14:14:31 EDT

## Previously Closed

> ↺ Closed 2026-08-24T17:29:54Z · done
>
> Fixed by b8559f36f 'fix(ace): stabilize async teardown and interaction waits' (2026-08-21): tests/ace/tui/widgets/test_vim_normal_key_containment.py now waits for bar.active_text_area() to mount (page.wait_for(lambda _state: active_text_area_mounted())) instead of grabbing it immediately, which is the full-lane/pass-in-isolation shape the bead described. Verified 2026-08-24 at 45806495f.
>
> Reopened 2026-09-15T22:23:54Z by a +1 from @sase-zw.8.7.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired broad ACE TUI full-parallel/pass-isolation umbrella; its close reason requires this node-specific task and forbids +1/reopen. |
| related | [bead:sase-qm][2] | 'Stabilize Vim normal-key containment tests under the full parallel lane'. The 45 errors in this bead's run 1 were all tests/ace/tui/widgets/test_vim_normal_key_containment.py and belong to that bead, not this one; all 45 passed on rerun... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qm/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: phase bead sase-n4.1 of epic sase-n4. During required just check verification, the tests/ace/tui/widgets/test_vim_normal_key_containment.py family failed intermittently under the full parallel lane while passing in isolation; the phase diff touched LLM usage-limit configuration and provider hooks, not ACE input handling. Fresh landing audit after just install ran the entire file in a 175-test focused bundle and it passed, confirming the full-lane/pass-isolation shape but not resolving it. Reproduce with just test-contention and durable full-run records, identify whether Textual timing, shared keymap/global state, or test cleanup owns the failure, and make the exact node family deterministic without weakening containment assertions. The historical broad task sase-ct is a retired umbrella that explicitly requires a new node-specific task for recurrences.

## Notes

[2026-08-16T18:15:22Z · sase-n4.land] RELATED: sase-ct — retired broad ACE TUI full-parallel/pass-isolation umbrella; its close reason requires this node-specific task and forbids +1/reopen.

[2026-08-25T22:01:15Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-09-15T22:22:55Z · sase-zw.8.7.land] Landing triage from proposing phase sase-zw.8.7.7 note #1: host full-run record 20260914T181445Z-dd672fd6cbd3-1871763-full-run.json, recorded 2026-09-14T18:22:59Z on clean dd672fd6cb, reports test_ctrl_space_action_is_gated_only_while_prompt_is_mounted and test_other_main_screen_vim_hosts_contain_normal_space. Both pass current-tree focused verification at main 449e1a8ec (2026-09-15). This is post-fix historical recurrence evidence, not a fresh same-tree reproduction; do not silently consider the 2026-08-21 fix proof these later records are retired. No duplicate task created. Remaining epic acceptance must inspect the recorded failure mechanism before keeping or retiring the two blanket baseline entries from 05be391f7.

## +1 Evidence

> **+1** by `sase-qx.land_2` · 2026-08-19 18:47:49 EDT
> **Observed since:** 2026-08-19 18:04:16 EDT
>
> Independent reproduction while landing sase-qx remaining bead-work guard. just check escalated (core-identity-changed after rust-install) to the full 14-worker suite: 34775 passed / 13 skipped / 45 ERRORS, all in tests/ace/tui/widgets/test_vim_normal_key_containment.py — AcePageGroup isolation leak 'notifications: expected 1, got 0'. The same file passed in isolation on this tree (45 passed in 58.90s via pytest -p no:randomly). Diff under test was launch_cwd_bead_work.py plus two docs paragraphs; no ACE vim/keymap code. Same full-lane/pass-isolation shape this bead already tracks. PROPOSED BY sase-qx.land remaining-work pass.

> **+1** by `08l` · 2026-08-20 11:39:45 EDT
> **Observed since:** 2026-08-20 10:57:21 EDT
>
> Independent reproduction while implementing wait_dependency_status_counts on 2026-08-20. Required just check passed fmt, Ruff, mypy, feature-flag lint, pyscripts, test-waits, changelog, patch terminology, Symvision, toobig, SASE validation, and committed-plan validation, then escalated to the full 14-worker scoped suite (rule: core-identity-changed) and failed only tests/ace/tui/widgets/test_vim_normal_key_containment.py: FAILED test_other_main_screen_vim_hosts_contain_normal_space plus ERRORS in test_ctrl_space_action_is_gated_only_while_prompt_is_mounted and test_other_main_screen_vim_hosts_contain_normal_space. The same file passed immediately on the unchanged tree with .venv/bin/python -m pytest tests/ace/tui/widgets/test_vim_normal_key_containment.py -vv: 45 passed in 57.59s. Local diff touches ACE Agents WAITING row dependency-count rendering and bead-status warmup, not Vim normal-key containment logic; this matches the existing full-parallel/pass-isolation family tracked here.

> **+1** by `sase-zw.8.7.land` · 2026-09-15 18:23:54 EDT
> **Observed since:** 2026-09-15 18:09:58 EDT
>
> PROPOSED BY sase-zw.8.7.7 note #1. Independent landing evidence: clean-tree full-run record 20260914T181445Z-dd672fd6cbd3-1871763-full-run.json (recorded 2026-09-14T18:22:59Z, after this task closed) contains both test_ctrl_space_action_is_gated_only_while_prompt_is_mounted and test_other_main_screen_vim_hosts_contain_normal_space. Both passed a focused run at current main 449e1a8ec; the new 05be391f7 blanket baseline masks these post-fix records. This is historical recurrence and current baseline impact, not a fresh same-tree failure or an asserted root cause. Investigate the recurrence under the existing narrow Vim containment task; do not create a duplicate or claim that current focused success retires the September records.

> **+1** by `sase-1j6.land` · 2026-10-09 23:14:16 EDT
> **Observed since:** 2026-10-09 22:19:16 EDT
>
> Proposed by sase-1j6.3 (note #3): vim containment tests hit a Textual text-area--gutter KeyError plus a focus leak under the full suite on 2026-10-09 in files that phase never touched; relayed by the sase-1j6 land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-ni: Stabilize Vim normal-key containment tests under the full parallel lane [ready]"]
```
