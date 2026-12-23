# Bead: sase-23j.1.1 — Land the CI repairs and prove them locally

[Bead Pages](../README.md) / [sase-23j.1](sase-23j.1.md) / sase-23j.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-23j--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.md) · **Assignee:** `sase-23j.1.1` · **Size:** medium
**Created:** 2026-12-22 20:28:23 EST · **Closed:** 2026-12-22 21:59:57 EST
**Plan:** [202612/ship\_sase\_0\_20\_0.md](https://github.com/sase-org/sase--plans/blob/main/202612/ship_sase_0_20_0.md)

## Description

green-master: take finalizer execution off the TUI startup path, fix the Python 3.12 worker crash and the config-token test race, recheck the two Statistics goldens, and land it as one release-visible fix commit.

## Notes

[2026-12-23T02:59:21Z · sase-23j.1.1] Repairs are in the working tree on 448bf2ebc8, for one host commit: `fix(ace): keep finalizer execution off the TUI startup path`.

STARTUP BUDGET: `sase.finalizers` is now a PEP 562 facade and `opened_workspaces` imports `sase._observed_repo_markers` at its use sites. Footprint 11,904,411 -> 11,362,853 bytes (-541,558, 111 fewer sase modules). Baseline lowered to 11,362,853, cap 11,366,949, 4,096 allowance and strict `<` kept, `sase.finalizers.controller` added to the deferred list. The same patch on e1ba0e8461 (origin/master at the time) also measures 11,362,853. All 97 finalizers submodules except worker_entry import cleanly alone, so the eager `__init__` was hiding no import cycle.

PYTHON 3.12: the rendering file under 3.12.13 with branch coverage and 2 xdist workers passed 8/8 before and after, so the worker crash did NOT recur locally. Fallback used: the CI traceback (job 158066825077) shows coverage `abs_file` -> `realpath` -> patched `abspath`. Calling `realpath` inside the patched window ends the old test in a pytest INTERNALERROR and passes with the new one (24 calls).

CONFIG TOKEN (sase-1vf): fixed test passed 400/400 on 8 workers and 250/250 serial. The old test also passed 400/400, so repetition alone does not show the race. With 10 ms added after each getter read, the old test fails 50/50 with the bead's error (`('token', 15) is ('token', 10)`) and the fixed test passes 50/50.

STATISTICS (sase-23d): 007e664bcf is an ancestor. The targeted `--check` on both files is clean: 10 passed, 10 unchanged, no drift.

CHECKS: the ten focused test files pass (115). `sase tool run -k check` (2fa966993ff625c438c1d0a0c235748f): every lint and validation stage passed; the test lane escalated to the full suite with 69,164 passed and 5 FAILED, so that run is recorded as red. Cause: athena ran out of memory during it (kernel oom_kill count 0 -> 6 between 21:05 and 21:13 EST, swap 0, load 282). One failure is xdist worker gw5 dying at about 21:10, the other four are expired waits. All five nodes then passed twice on this tree and twice on clean 448bf2ebc8, and the worker-crash node passed 60/60 on each. The full check was not rerun; Master Gate on the landed commit is the next full proof.

An earlier check (1379f6f435281ff6137404097b182104) stopped at symvision on sase-bob pragmas in untouched files. That is the stale external clone tracked by sase-20b; `sase repo open sase-bob` cleared it.

[2026-12-23T02:59:57Z · sase-23j.1.1] Verified on 448bf2ebc8 plus the phase patch: TUI startup footprint 11,362,853 bytes under the new 11,366,949 cap (was 11,904,411, red); finalizers facade lazy with run_finalizers still patchable; rendering file clean on Python 3.12 with coverage and xdist, and isolated from realpath; config-token test 650/650, and 50/50 with the race forced where the old test fails 50/50; both Statistics files clean with 10 images unchanged. All lint gates passed. The full-suite lane had 5 failures of about 69,000 while athena was out of memory; all five pass on rerun here and on the clean base. Details in note 1. Not yet proven: Master Gate on the landed commit, which sase-23j.1.2 owns.

## Dependencies

- **Blocks:** [sase-23j.1.2](sase-23j.1.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23j.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23j.1.1/README.md) | [sase-23j.1.1](sase-23j.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`859f17b`](https://github.com/sase-org/sase/commit/859f17bd077695d956306286e0d56611b0eed93f) | fix(ace): keep finalizer execution off the TUI startup path | [sase-23j.1.1](sase-23j.1.1.md) | 2026-12-22 22:01:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.1][1] | Verify the evidence note rendered | 2 |
| read-by | [agent:sase-23k.1.2][2] | Check whether the TUI import budget overrun is already repaired | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23j.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.2/README.md

<!-- sase:referenced-by:end -->
