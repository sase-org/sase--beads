# Bead: sase-ok — sase-telegram CI: extractions/setup-just@v2 intermittently fails with 'no release for just matching version specifier'

[Bead Pages](../README.md) / sase-ok

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04q--5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04q.md) · **Size:** small
**Created:** 2026-08-17 09:50:33 EDT · **Closed:** 2026-08-24 13:27:31 EDT

## Description

sase-org/sase-telegram CI (check 3.12 and check 3.13 jobs) intermittently fails at the extractions/setup-just@v2 step with ##[error]no release for just matching version specifier. Reproduced 3 times in a row on the same commit 62ddbda (fix(tests): build the flag_triage test gate through its real factory) across reruns of workflow run https://github.com/sase-org/sase-telegram/actions/runs/32035997991 -- each rerun failed at the identical setup-just step, alternating which of check (3.12)/(3.13) hit the error first (the other job then shows cancelled/skipped). Confirmed via 'gh run view 32035997991 --repo sase-org/sase-telegram --log-failed': the step logs 'Run extractions/setup-just@v2' then immediately errors with 'no release for just matching version specifier' after ~10s, with no other diagnostic. Likely cause: GitHub API rate limiting on unauthenticated requests made by extractions/setup-just@v2 to resolve the 'just' release matching its version specifier, or a release-metadata problem with that action version. This is pre-existing CI infra flakiness, not caused by or specific to commit 62ddbda -- that commit is a correct, locally-verified fix (just check passed: 581 tests, ruff/mypy clean) that is blocked from showing green CI purely by this infra issue. Proposed fix: pin extractions/setup-just to an explicit just version instead of resolving 'latest'/an unpinned specifier, and/or pass a github-token input to the action to avoid unauthenticated API rate limits, or switch to an alternative just-install method (e.g. install via cargo or a pinned release URL directly).

## Notes

[2026-08-17T13:50:55Z · 04q--5] RELATED: sase-m4 (in-progress epic 'Stabilize GitHub Actions') — topically similar (a CI job also broke due to missing/misresolved 'just' tooling), but scoped to the sase repo's own default-branch CI (release-core-floor-smoke job missing the just binary entirely: FileNotFoundError), not sase-telegram's separate CI workflow or the extractions/setup-just@v2 action. Different repo, different action, different root cause -- not a duplicate or causally linked, just adjacent context.

## Lineage

```mermaid
flowchart TD
    n0["sase-ok: sase-telegram CI: extractions/setup-just@v2 intermittently fails with 'no release for just matching version specifier' [closed]"]
```
