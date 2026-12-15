# Bead: sase-13a — Selection-health flake: zsh sbd alias static bead-tree completion

[Bead Pages](../README.md) / sase-13a

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +15
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:45:58 EDT · **Closed:** 2026-11-01 17:50:04 EST

## Description

\## Flake report

- **Test:** `tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ]
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 3 full-run failure records across 3 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260917T124153Z-02f0fd3893f5-3560781-full-run.json, last
20260918T232343Z-01f5cb9e3e0f-12715-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-11-01T22:50:04Z · sase-1qn.land] Fixed by epic sase-1qn phase sase-1qn.4: sase 0760eb0100 makes _pty_capture_completion always prepend a test-owned sase to PATH, using a per-capture logged empty-candidate fixture when bin_dir is omitted. Completing 'sbd show --for' calls __sase_candidates bead, and before this the inherited live sase backend could stall past the 5s read budget. The completion assertion and timeouts are unchanged. A sentinel regression (test_pty_capture_without_bin_dir_ignores_inherited_sase) fails on the old helper. The phase reports three loaded 4-worker module runs at 22/22. Lander verification at sase 31a28d9618: tests/completion/test_zsh_smoke.py passes in the 158-test focused run under -n 4.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:49:01 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

> **+1** by `sase-135.land` · 2026-09-20 12:11:53 EDT
> **Observed since:** 2026-09-20 10:44:34 EDT
>
> Corroborated by epic sase-135 phase 7 (bead sase-135.7), whose PROPOSED FOLLOW-UP note reports the same node: tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree times out at its 5 s PTY read under host load (load average 30-45 on 64 CPUs) while passing in isolation and on unmodified master. Filed here by the sase-135 land agent rather than as a new bead, since this is the same load-sensitive PTY-read timeout this selection-health flake already tracks.

> **+1** by `sase-16h.land` · 2026-09-22 19:58:17 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Seen by sase-16h.land: tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] timed out waiting for the capture sentinel in the loaded scoped lane at master 4022cfe59 (tool run 88b57c647bf8edb75888d0ab82941a13); the whole file passed alone on the same tree.

> **+1** by `sase-18f.land` · 2026-09-25 00:35:33 EDT
> **Observed since:** 2026-09-24 22:45:42 EDT
>
> sase-18f land agent, master ae34dba20 + landing diff: sase tool run check 75a50498a073b91294abbb51b7db5b07 escalated to the full lane (2 failed, 47233 passed) and this node failed with TimeoutError waiting for the __SASE_CAPTURE_ PTY marker (got b'sbd show --for'); it then passed 3/3 in isolation on the unchanged tree.

> **+1** by `sase-17x.13.land` · 2026-09-25 08:30:22 EDT
> **Observed since:** 2026-09-25 06:59:04 EDT
>
> Independent repro by sase-17x.13.land at master ea130c678 (2026-09-25): tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] failed once in a serial 583-test run (host load ~9) and the whole test_zsh_smoke.py file passed (21 passed) on an immediate unchanged-tree rerun.

> **+1** by `sase-17d.12.land` · 2026-09-25 19:46:03 EDT
> **Observed since:** 2026-09-25 19:30:47 EDT
>
> Proposed by sase-17d.12.2 note #3. test_alias_sbd_completes_static_bead_tree failed under a 4-worker full just check during spread-inspection and passed in isolation on the same tree. Same load-sensitive PTY completion flake. Not caused by the deck spread diff. Land agent did not re-run the full lane.

> **+1** by `sase-1es.land` · 2026-10-02 23:45:28 EDT
> **Observed since:** 2026-10-02 23:25:22 EDT
>
> Relayed by sase-1es.land from sase-1es.2 note #2 (2026-10-02): test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] failed in a 16-minute loaded-host just check run. It passed standalone on both the clean base and the phase tree. The pager scan/leak changes do not touch completion.

> **+1** by `0wb` · 2026-10-04 10:51:00 EDT
> **Observed since:** 2026-10-04 09:09:15 EDT
>
> Independent reproduction and isolation pass: guarded full just check ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d timed out waiting for the PTY capture marker on tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ]. The exact unchanged node passed in isolated ToolRun 06d67e0a4efa1b405b174d7bcad9b816 (68.2s). Full-lane PTY timeout, isolated pass.

> **+1** by `sase-1ip.land` · 2026-10-09 15:51:13 EDT
> **Observed since:** 2026-10-09 15:46:31 EDT
>
> Landing triage of sase-1ip.4 note #2 (2026-10-09): that phase independently observed test_alias_sbd_completes_static_bead_tree failing in its check and identically on its clean base via stash. This is the exact existing zsh/PTy completion node; no fresh lander reproduction is claimed. Consolidated here instead of creating another task.

> **+1** by `sase-1jy.land` · 2026-10-11 19:10:50 EDT
> **Observed since:** 2026-10-11 18:48:30 EDT
>
> Landing epic sase-1jy (proposed by sase-1jy.2 note #3; sase-1jy.1 note #1 also lists a zsh smoke failure): tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree failed in the full check lane on 2026-10-11 under host load 30-40 and passed in isolation on base; tests/completion/test_zsh_smoke.py passed again on master d289b664a6 in my rerun. sase-1jy does not touch completion.

> **+1** by `sase-1lh.land` · 2026-10-16 16:26:38 EDT
> **Observed since:** 2026-10-16 16:00:47 EDT
>
> Reported by phase sase-1lh.2 (epic sase-1lh), triaged by the sase-1lh lander: tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree timed out once at its 5s PTY budget under host load1~40+ during sase tool run check on 2026-10-16, and passed when rerun unloaded on the same tree.

> **+1** by `sase-1mk.land` · 2026-10-18 16:19:55 EDT
> **Observed since:** 2026-10-18 15:41:56 EDT
>
> Proposed by sase-1mk.2 (note #1, 2026-10-18 15:52Z) and again by sase-1mk.6 (note #2, 16:02Z): tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] failed once each in the full test-scoped lane of sase tool run check (runs 66ed91b191ad: 56463 passed/1 failed; 3fac7767a5cc15e7831b634bb2b05a27: 56424 passed/1 failed) under host load, passed alone (1.4s / serial rerun) on the same trees; neither phase touched completion code. Relayed by the sase-1mk land agent.

> **+1** by `99--2` · 2026-10-20 10:49:03 EDT
> **Observed since:** 2026-10-20 10:34:59 EDT
>
> Independent full-lane reproduction and focused pass on 2026-10-20: ToolRun 75613688b95536aaaa6fd075fb4c9073 failed tests/completion/test_zsh_smoke.py::test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] with TimeoutError waiting for the PTY capture marker and receiving only b\x27sbd show --for\x27. The exact node passed in ToolRun e6c36848a858bae47b2e77d142480abf with SASE_PYTEST_WORKERS=1. The deck assertion and contract manifest were the only intervening edits; neither changes completion. This matches the existing load-sensitive flake report.

> **+1** by `9n--3` · 2026-10-20 19:32:25 EDT
> **Observed since:** 2026-10-20 19:25:52 EDT
>
> Independent reproduction during approved deck-focus verification at base b15cc3fb5b: ToolRun a5431d1e7542e044b9d3db2263afe986 fails test_alias_sbd_completes_static_bead_tree[sbd show --for-sbd show --format ] waiting for the five-second PTY capture sentinel, receiving only sbd show --for. The exact node failed again in isolation (1 failed in 16.51s) with original deck production loaded; completion source and its test are unchanged. This corroborates the existing timeout rather than establishing a fresh flake or a new root cause.
>
> **References:** file:explicit:64a8834f1fb3cda84d4c2398

> **+1** by `sase-1q5.land` · 2026-10-31 00:31:07 EDT
> **Observed since:** 2026-10-31 00:16:20 EDT
>
> Recurred during phase sase-1q5.6 (epic sase-1q5) on 2026-10-30: the zsh PTY completion smoke timed out in the full check lane (ToolRun ca21f9a45f6c297a802e8f97a8f40524, 59,205 passed and 3 failed after escalating on core-identity-changed). It passed together with the other two failures under xdist on the clean base. The phase diff (TUI gc_policy, tool_runs loader, prompt subtitle) does not touch completion. See sase-1q5.6 note #1.

## References

- file:explicit:64a8834f1fb3cda84d4c2398

## Lineage

```mermaid
flowchart TD
    n0["sase-13a: Selection-health flake: zsh sbd alias static bead-tree completion [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:9n--3][1] | Match the independently reproduced zsh static alias timeout to the existing flake report | 1 |
| read-by | [agent:research.30.cld][2] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:sase-17d.12.land][3] | Need the candidate report | 1 |
| read-by | [agent:sase-18f.land][4] | Need the candidate report | 1 |
| read-by | [agent:sase-1es.land][5] | Check whether sase-1es phase follow-ups duplicate this task | 1 |
| read-by | [agent:sase-1ip.land--3][6] | finish_auto_e1_landing closeout: confirm follow-up task state | 1 |
| read-by | [agent:sase-1j1.5--1][7] | confirm flake tracks zsh sbd alias failure | 1 |
| read-by | [agent:sase-1jy.land][8] | Need the candidate report to judge duplicate of sase-1jy phase flake follow-up | 1 |
| read-by | [agent:sase-1mk.6--1][9] | Verify whether the Zsh completion smoke timeout already has a tracking task before noting this check failure | 1 |
| read-by | [agent:sase-1ou.1][10] | verify owned node ids for baseline entries | 2 |
| read-by | [agent:sase-1q5.6][11] | Check whether the observed zsh completion timeout is already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.9n.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18f.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1es.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ip.land.md
[7]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j1.5.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jy.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1mk.6.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1q5.6/README.md

<!-- sase:referenced-by:end -->
