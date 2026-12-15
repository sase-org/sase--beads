# Bead: sase-1gz — sase-core flake: federation\_worker listener\_creates\_private\_socket\_and\_rejects\_symlink fails under the parallel sase-core gate

[Bead Pages](../README.md) / sase-1gz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +15
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.land.md) · **Size:** large
**Created:** 2026-10-05 20:19:48 EDT · **Closed:** 2026-11-01 17:49:57 EST

## Description

\## Flake report

- **Test:** `crates/sase_gateway/src/federation_worker/imp/tests/ipc.rs::listener_creates_private_socket_and_rejects_symlink`
- **Repro:** `sase tool run check (in sase-core)`

Proposed by sase-1g4.4 note #8 (epic sase-1g4, model-core phase, 2026-10-05) and filed by the sase-1g4 land agent. During `sase tool run check` in sase-core (commit 16095fcf plus the builtin effort-completion test), sase_gateway failed in two runs. Each run failed a different test: once a sudo_runner dispatch ETXTBSY (already tracked as sase-15h), and once this federation_worker IPC test about socket symlink rejection. Both passed when rerun alone on the same tree. The phase did not touch sase_gateway. Observed fail rate: 1 of 2 parallel gate runs. It did not reproduce serially. The phase note did not record the exact assertion text. Start by running the test in a loop under parallel load and checking whether the listener's socket-path recovery (federation_worker/imp/listener.rs recover_socket_target) races with a shared temp dir.

## Notes

[2026-10-06T00:20:47Z · sase-1g4.land] Related: sase-15h (the same sase-1g4.4 parallel sase-core gate run also hit the sudo_runner ETXTBSY flake tracked there). Typed related link not recorded because sase artifact link add currently fails with sase-1gs.

[2026-11-01T22:49:57Z · sase-1qn.land] Fixed by epic sase-1qn phase sase-1qn.3: sase-core 02eb6961 wraps the federation listener's flock File in a FederationLock guard that explicitly unlocks on Drop. A duplicated descriptor (for example one inherited by a concurrently forked child before exec) can no longer keep the lock alive and turn symlink rejection into AlreadyRunning. Six listener_lock_tests were added, including duplicate_descriptor_does_not_block_symlink_rejection, which failed before the fix and passes after. The phase reports a loaded 20/20 gateway-lib loop, mutation checks of the mode and symlink assertions, and a green sase-core check (ToolRun f0bef2d0e68520ec96d40a4dbf7f2626). The fix is on sase-core master and inside sase's pin e60f3e1658.

## +1 Evidence

> **+1** by `sase-1ip.land` · 2026-10-10 06:58:36 EDT
> **Observed since:** 2026-10-10 06:53:09 EDT
>
> Relayed from sase-1ip landing note #4 (2026-10-09): core ToolRun 6073ab9106d5cf969d698ea04884f008 failed federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink with AlreadyRunning under parallel load; the same node passed isolated, 3 repeated runs, the full 243-test gateway run, and full core ToolRun 6f6ede886bd32d4e0214f606ed854d1d. Exact existing node, unrelated to autonomy/mutate.rs provenance change. No fresh reproduction by this renewed land audit. Prior epic note called it the same kind as other flakes; this records it against the correct node-specific task.

> **+1** by `0zh--2` · 2026-10-10 14:40:14 EDT
> **Observed since:** 2026-10-10 14:09:27 EDT
>
> Independent reproduction: sase-core ToolRun c89d5c356878cea3f27ca1ba02894cd5 failed listener_creates_private_socket_and_rejects_symlink with AlreadyRunning under the parallel check; the exact test passed in isolation via just test -p sase_gateway.

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:49 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> Proposed by sase-1jx.3 note #1: sase-core check during the core-classify phase hit NEW federation_worker listener_creates_private_socket_and_rejects_symlink ('federation worker is already running for .../worker.sock') while project_onboarding tests were green; unrelated to sase-1jx.

> **+1** by `sase-1kk.land` · 2026-10-13 18:37:56 EDT
> **Observed since:** 2026-10-13 18:27:03 EDT
>
> Epic sase-1kk land triage: phase sase-1kk.2 (sase-core archive store, note #1) saw sase_gateway federation_worker ipc listener_creates_private_socket_and_rejects_symlink fail under the full parallel sase-core gate (stale worker.sock) and pass alone; that phase touched only agent_archive/agent_custody, not sase_gateway.

> **+1** by `sase-1li.land` · 2026-10-16 18:16:53 EDT
> **Observed since:** 2026-10-16 18:06:27 EDT
>
> Relayed independent phase evidence from sase-1li.1 notes #1-2 (2026-10-16): federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink failed under the parallel sase-core check and passed in isolation. The phase changed bead launch claims and bindings, not gateway IPC. Exact existing node; no new lander reproduction claimed.

> **+1** by `sase-1m3.7.1.land` · 2026-10-18 18:44:56 EDT
> **Observed since:** 2026-10-18 18:26:19 EDT
>
> Corroborated from sase-1m3.7.1.5 note #7 (PROPOSED FOLLOW-UP, triaged by sase-1m3.7.1 land): sase-core ToolRun eb497afb7f740fc9341d6fe799f57732 (2026-10-18) exited 101 with listener_creates_private_socket_and_rejects_symlink at ipc.rs:42 returning AlreadyRunning for the temp worker.sock, after all core lib/integration and Python binding tests passed. Exact test passed alone on the unchanged tree (just test -p sase_gateway listener_creates_private_socket_and_rejects_symlink) and the whole-gate retry 1b69537c51496b32559ca24cfe13dca1 passed. No gateway source was touched by the project-stats work.

> **+1** by `sase-1my.land` · 2026-10-19 14:06:43 EDT
> **Observed since:** 2026-10-19 13:50:27 EDT
>
> Relayed from sase-1my.4 PROPOSED FOLLOW-UP (note #1, 2026-10-19): sase-core ToolRun f8fa8d4a0fff21c80f864529159f3914 failed federation_worker listener_creates_private_socket_and_rejects_symlink with AlreadyRunning under the parallel gate; script tests 94/94 passed and the phase (PyPI headroom scripts/workflow) did not touch sase_gateway. Filed by the sase-1my land agent.

> **+1** by `sase-1n8.land` · 2026-10-20 09:50:29 EDT
> **Observed since:** 2026-10-20 09:35:07 EDT
>
> Relayed by the sase-1n8 land agent from PROPOSED FOLLOW-UP sase-1n8.5 note #1 (2026-10-20). sase-core 'sase tool run check' for commit 2f433851 (managed_tmp apply_pressure_liveness only) exited 101 on federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink, an apparent parallel shared-socket-path collision. The test passed in isolation on the same tree. The phase proposed giving the test a unique temporary socket path.

> **+1** by `sase-1ok.land` · 2026-10-26 22:03:49 EDT
> **Observed since:** 2026-10-26 21:53:39 EDT
>
> Relayed independent reproduction from sase-1ok.1 notes #2-3 during landing: federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink failed once under parallel sase-core check load and passed alone and per-package on the unchanged tree. The phase changed only the agent-scan name candidate filter. Same exact existing flaky node; no new task and no fresh lander reproduction claimed.

> **+1** by `sase-1ou.2.1.land` · 2026-10-27 17:50:08 EDT
> **Observed since:** 2026-10-27 17:44:54 EDT
>
> Relayed from proposing bead sase-1ou.2.1.1 note 2: core check 368488858077809ada7e7a75e54808a6 failed only federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink with unexpected already-running worker; ToolRun store tests and timeout bindings passed. Later unchanged listener passed in final core check b2631e20ccc7a88c5b307a70b5c3f5bd. Same signature as this open task; no new task.
>
> **References:** file:explicit:b0d1fd4be5d7f8c6c632927d

> **+1** by `15q--code` · 2026-10-29 01:54:46 EDT
> **Observed since:** 2026-10-29 01:25:05 EDT
>
> Independent reproduction in ToolRun c640419837834e46635ec6b119452221 (2026-10-29): the full sase-core check failed federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink because the fixture worker.sock was reported already running. This run touched only bead/read_model; focused read-model and parity tests passed.

> **+1** by `sase-1pj.5.1.land` · 2026-10-30 13:37:41 EDT
> **Observed since:** 2026-10-30 13:27:32 EDT
>
> Relayed independent evidence from proposing phase sase-1pj.5.1.1 note #2: core check f5f47f7b0b5093c86232d63010ee52a7 failed federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink with AlreadyRunning at host load about 27. The same node passed alone and the full sase_gateway library rerun passed 243 tests. No fresh lander reproduction claimed; exact existing node, no duplicate task.

> **+1** by `sase-1q4.land` · 2026-10-31 07:32:03 EDT
> **Observed since:** 2026-10-31 07:14:37 EDT
>
> sase-1q4 land (from sase-1q4.2 note #1, epic sase-1q4 vocab phase, 2026-10-30): listener_creates_private_socket_and_rejects_symlink failed again during the parallel sase-core sase tool run check for the wait_target vocabulary commit d7b00dd7 and passed when rerun alone on the same tree.

> **+1** by `16p--code` · 2026-11-01 11:18:35 EST
> **Observed since:** 2026-11-01 09:47:52 EST
>
> Independent reproduction on rustfmt-only fix tree (staged_handoff mod.rs/recovery.rs/tests.rs + py mod.rs, uncommitted): sase tool run check 8dff86de68de908878904c6a7a20c63d -> 242 passed, 1 failed on federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink (federation worker already running for .../worker.sock). Same test passes in isolation: just test -p sase_gateway --lib listener_creates_private_socket_and_rejects_symlink -> 1 passed. Failure is in federation_worker ipc, untouched by this fix; treating as known flake, not a regression.

> **+1** by `sase-1qk.1` · 2026-11-01 12:33:06 EST
> **Observed since:** 2026-11-01 12:06:50 EST
>
> Independent reproduction on rustfmt-only sase-core tree (staged_handoff mod.rs/recovery.rs/tests.rs + sase_core_py staged_handoff/mod.rs, uncommitted vs dc5383f6): sase tool run check 2626341b32fbd577585fa8ee21abf849 exited 101 after fmt-check/features/clippy passed; sase_gateway lib 242 passed, 1 failed on federation_worker::imp::tests::ipc::listener_creates_private_socket_and_rejects_symlink at ipc.rs:42 (federation worker already running for .../worker.sock). Formatting-only change; gateway IPC untouched. Known flake, not a regression from this phase.

## References

- file:explicit:b0d1fd4be5d7f8c6c632927d

## Lineage

```mermaid
flowchart TD
    n0["sase-1gz: sase-core flake: federation_worker listener_creates_private_socket_and_rejects_symlink fails under the parallel sase-core gate [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15q--code][1] | Check the existing flake bead for the unrelated full-gate failure | 1 |
| read-by | [agent:research.30.cld][2] | research: backlog epic chain seed outcome/reopen check | 1 |
| read-by | [agent:research.3y.cdx][3] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][4] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][5] | Audit recently created task beads for 48h impact ranking | 1 |
| read-by | [agent:research.5g.grk][6] | Characterize recurring sase-core CI failures, flake catalog, and current master-red work | 1 |
| read-by | [agent:sase-1my.4][7] | Cite existing flake beads for unrelated sase-core check failures | 1 |
| read-by | [agent:sase-1om.2--1][8] | Need to confirm known flake tracks this exact test failure | 1 |
| read-by | [agent:sase-1pj.5.1.land][9] | Confirm status of follow-up dispositions recorded by the prior sase-1pj.5.1 lander | 1 |
| read-by | [agent:sase-1qk.1][10] | Need flake bead details before +1 from sase-core check failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.15q.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5g.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1my.4/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1om.2.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.5.1.land.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1qk.1/README.md

<!-- sase:referenced-by:end -->
