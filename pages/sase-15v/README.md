# Bead: sase-15v — core-pin-ratchet workflow aborts on exit 2 after applying the bump, so it never opens a pin PR

[Bead Pages](../README.md) / sase-15v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.24.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.final/README.md) · **Size:** small
**Created:** 2026-09-21 19:33:49 EDT · **Closed:** 2026-09-22 12:30:01 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15p][1] | sase-15p.1 landed provider_usage_normalize_agy_usage in sase-core without a pin bump; the broken bot could not propose it, turning the Master Gate red |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15p/README.md

<!-- sase:links:end -->

## Description

The scheduled Core Pin Ratchet workflow fails on every run that has a pending bump, so sase-core-revision.txt is only ever bumped by hand and pin drift turns the Master Gate red.

---

\## Bug

- **Location:** `.github/workflows/core-pin-ratchet.yml (apply step) + tools/ratchet_core_revision (EXIT_RATCHET returned after a successful apply)`

`.github/workflows/core-pin-ratchet.yml` runs the step under `set -euo pipefail`. It first calls `python3 tools/ratchet_core_revision --check || status=$?` (exit 2 = bump pending, handled), then calls the apply path **bare**: `python3 tools/ratchet_core_revision`. The apply path in `tools/ratchet_core_revision` writes the new SHA and then `return EXIT_RATCHET` (2) (lines ~115-117; `main` documents "2 means a ratchet is pending, reported, or applied"). Under `set -e`, that exit 2 aborts the step before `git checkout -b`/`git push`/`gh pr create`, so the bot never opens a pin-bump PR.

Reproduce:
1. `gh run list --workflow core-pin-ratchet.yml -L 8` → every scheduled run is `failure` (2026-09-19 → 2026-09-21, ~18-22s each).
2. The latest run's log shows `sase-core pin ratchet 2857d6a1c80d -> 88864065127e applied` followed by `Process completed with exit code 2`.
3. Locally: `python3 tools/ratchet_core_revision; echo $?` in a checkout whose pin trails sase-core HEAD prints `... applied` and exits 2.

Fix direction: in the workflow, run the apply as `python3 tools/ratchet_core_revision || [ $? -eq 2 ]` (or make the apply path return 0 after a successful write and keep 2 only for `--check`/`--report-only`), and add a unit test for the apply exit code.


The 6-hourly ratchet was meant to keep `sase-core-revision.txt` tracking sase-core HEAD (docs/rust_backend.md:777-779 says it "opens a PR when a bump is pending"). In practice all 57 commits that ever touched the pin were hand-bumped by agents or the user; 0 came from the bot. Agents that land a sase-core binding plus a sase caller must remember to bump the pin by hand, and when they forget, the Master Gate goes red: as of 2026-09-21 ~20:15Z the lint step "Check pinned core bindings" fails on every master push (`sase_core_rs 0.34.70 is missing 1 of 680 required binding(s): provider_usage_normalize_agy_usage`), because pin 2857d6a predates sase-core 45a966c. A working bot would have proposed the bump automatically. Found during the sase-core agent-maintainability research (research.24 consolidation).

## Notes

[2026-09-22T16:30:01Z · sase-165.land] Fixed by sase-165.4 (1404010b1): core-pin-ratchet.yml captures the apply exit status and fails only on codes other than 0/2; the tool keeps its exit-2-on-apply contract. Verified end-to-end by the sase-165 land agent: manual workflow_dispatch run 35754368140 succeeded and the bot opened PR #302 (chore(core-pin): bump pinned sase-core revision to 035851e0dad8).

## +1 Evidence

> **+1** by `sase-14n.15.land` · 2026-09-21 20:24:26 EDT
> **Observed since:** 2026-09-21 19:20:44 EDT
>
> sase-14n.15 land: impact at master 1567269ca: pinned sase-core 2857d6a1 (sase-core-rs 0.34.70) lacks provider_usage_normalize_agy_usage (core-floor-probe stale_actionable, in v0.34.71), so tests/llm_provider/test_agy_usage_probe.py::test_agy_usage_probe_auth_prompt_is_logged_out_fast returns 'error' instead of 'unauthenticated' after just install; sase tool run check 49a0b5a3f03c73ae254e349f4616a50e.

## Lineage

```mermaid
flowchart TD
    n0["sase-15v: core-pin-ratchet workflow aborts on exit 2 after applying the bump, so it never opens a pin PR [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Check agy probe relation | 1 |
| read-by | [agent:sase-165.4][2] | Need related ratchet context for sase-165.4 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-165.4/README.md

<!-- sase:referenced-by:end -->
