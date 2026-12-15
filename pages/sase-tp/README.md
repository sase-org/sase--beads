# Bead: sase-tp — Master CI churn outpaces run completion: no way to observe a green master CI run

[Bead Pages](../README.md) / sase-tp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-th.7--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-th.7.md) · **Size:** large
**Created:** 2026-08-25 13:13:02 EDT · **Closed:** 2026-08-28 15:34:27 EDT

## Description

Master receives a push every 5-10 minutes from many concurrent agents while a full CI run (GitHub Actions on this repo) takes up to ~2 hours. Newer pushes keep cancelling/superseding in-flight runs before they finish, so it is currently impossible in practice to observe a completed, non-cancelled CI run against a still-current master HEAD -- the acceptance signal epics rely on ('confirm a green master CI run') cannot be produced. Discovered while landing epic sase-th (Repair the red master CI lanes) at its land phase sase-th.7: two separate ~1.5h monitor windows polling 'gh run list --repo sase-org/sase --branch master --workflow CI' every 60s never observed a completed non-cancelled run against a still-current HEAD; runs kept getting superseded by the next push every few minutes. The only run that did complete during ~3h of observation (32862277023, sha 9fb3a1805e4) was already stale (many commits behind) by the time it finished, and even then only completed because master briefly slowed down. Same underlying issue independently blocked epic sase-m4 (Stabilize GitHub Actions) at its m4.6 phase, which never reached final acceptance for the identical reason (no green master CI run observed) before being closed with that item unmet.

---

\## Bug

- **Location:** `CI workflow config (.github/workflows/*.yml) and/or master merge/push process in sase-org/sase`

Run: while true; do gh run list --repo sase-org/sase --branch master --workflow CI --limit 1 --json databaseId,headSha,status,conclusion; sleep 60; done for 90+ minutes and observe the headSha changing every few minutes while status never reaches a non-cancelled 'completed' against the latest HEAD.

Blocks any epic or process that requires observing a green master CI run as an acceptance criterion; forces land agents to substitute local check-full/test-visual plus best-effort attribution of the one stale completed run instead of the real signal.

## Notes

[2026-08-28T19:34:27Z · sase-um.land] Resolved by epic sase-um phase sase-um.1: .github/workflows/master-gate.yml (5d8872f4d) is a per-SHA push lane (concurrency group master-gate-${{ github.sha }}, cancel-in-progress: false), so a newer push can no longer cancel an earlier commit's run, and sase-um.3 (840dd3eb4) moved the ~107-minute exhaustive lane off the master push path into the scheduled full.yml. The acceptance signal this bead says cannot be produced now exists: measured 2026-08-28, 47 completed Master Gate runs against 46 master commits in the trailing 24h, with a single cancellation in the last 50 runs (33127407974, a run whose sibling shards were cancelled while test (1) was already failing, not a push supersession). ci_watch reads the gate HEAD-scoped through a gating_workflows allowlist rather than actstat's settled-commit record. Note that master CI green-ness itself is still not durable (Full CI is red on visual-test / test (3.13) / coverage-contexts); that is tracked as remaining sase-um epic work, not as this bead's observability defect.

## Lineage

```mermaid
flowchart TD
    n0["sase-tp: Master CI churn outpaces run completion: no way to observe a green master CI run [closed]"]
```
