# Bead: sase-pt.2 — Exercise SASE\_RELEASE\_TOKEN and open the release PR

[Bead Pages](../README.md) / [sase-pt](README.md) / sase-pt.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.064](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.064.md) · **Assignee:** `sase-pt.2` · **Size:** small
**Created:** 2026-08-18 10:34:47 EDT · **Closed:** 2026-08-18 12:20:11 EDT
**Plan:** [202608/research\_artifacts\_first\_release.md](https://github.com/sase-org/sase--plans/blob/main/202608/research_artifacts_first_release.md)

## Description

release_pr: push one trigger commit to master so the release job runs under the new token, then confirm release-please opens the repo's first release PR instead of failing with the "GitHub Actions is not permitted to create or approve pull requests" error.

## Notes

[2026-08-18T15:01:05Z · sase-pt.2] TOKEN DIAGNOSIS: trigger commit a5a6b1b (docs: mention the optional wait argument on #research_swarm) is on origin/master. Publish run 32151591839 failed in 5s on the release job: `release-please failed: Bad credentials`. This is HTTP 401, not the previous `GitHub Actions is not permitted to create or approve pull requests` error, so the workflow did use secrets.SASE_RELEASE_TOKEN (repo secret present, updated 2026-08-18T14:25:10Z) rather than falling back to GITHUB_TOKEN. Secret name matches sase-github; publish.yml token expression is identical; sase-github published v0.2.5 today with the same arrangement. Org and repo workflow permissions still have can_approve_pull_request_reviews=false. Conclusion: the secret value is invalid (expired, revoked, truncated, or not a GitHub PAT). Cannot read it back. workflow_dispatch skips the release job, so another master push is required after the user replaces the secret. No PR opened. Staged RP branch still at 3b82a0d. Agreed first version remains v0.2.0 (option A). Asking the user to update SASE_RELEASE_TOKEN.

[2026-08-18T15:04:08Z · sase-pt.2] TOKEN STILL INVALID AFTER "UPDATE": pushed a second trigger commit (23367af, docs: state Python/sase version requirements in README). Publish run 32152110050 failed in 12s with the identical `release-please failed: Bad credentials` error. Checked `gh api repos/sase-org/sase-research-artifacts/actions/secrets/SASE_RELEASE_TOKEN`: created_at and updated_at are BOTH still 2026-08-18T14:25:10Z -- the exact same timestamp recorded in the prior diagnosis before the user said the token was updated. GitHub recorded no new secret write. Asking the user again rather than re-pushing, since another push against the same bad credential will only fail the same way.

[2026-08-18T15:11:03Z · sase-pt.2] TOKEN STILL 401 AFTER THIRD TRIGGER: honored both user answers (token updated; GitHub timestamp supposedly stale) and pushed trigger 7be097a (docs: mention just test-wheel in the agent build commands). Publish run 32152534076 failed in 11s with the identical `release-please failed: Bad credentials` error. GitHub still reports SASE_RELEASE_TOKEN created_at=updated_at=2026-08-18T14:25:10Z — unchanged through all three post-secret Publish runs (32151591839 / a5a6b1b, 32152110050 / 23367af, 32152534076 / 7be097a). No org secret, no pypi-env secret. Token is being injected (not empty GITHUB_TOKEN fallback): CI run 32152534558 also failed at checkout of public sase-org/sase with `could not read Username` because actions/checkout used the same invalid PAT. Pre-secret CI on 24daa87 was green. sase-github SASE_RELEASE_TOKEN is a different secret (updated 2026-06-08T17:32:20Z) and still publishes. Staged RP branch still at 3b82a0d. No PR opened. Will not push another trigger until updated_at actually changes or a different token source is specified.

[2026-08-18T15:16:09Z · sase-pt.2] HONORED DO-NOT-PUSH: Q3 answer was re-save the secret first. Re-checked gh api repos/sase-org/sase-research-artifacts/actions/secrets/SASE_RELEASE_TOKEN: created_at=updated_at=2026-08-18T14:25:10Z still (unchanged through runs 32151591839 / a5a6b1b, 32152110050 / 23367af, 32152534076 / 7be097a). No org secret, no pypi-env secret. No PR opened. Staged RP branch still 3b82a0d (v0.2.0). Polling GitHub for a new updated_at before any fourth trigger commit.

[2026-08-18T15:20:14Z · sase-pt.2--4] WAIT MONITOR FALSE-NEGATIVE: previous poller died in 2s because /bin/sh has no $SECONDS (Illegal number), then printed SECRET_UNCHANGED. Independent re-check of gh api repos/sase-org/sase-research-artifacts/actions/secrets/SASE_RELEASE_TOKEN still reports created_at=updated_at=2026-08-18T14:25:10Z. No fourth trigger. Asking user to confirm the repo Actions secret was actually re-saved (or name a different token source).

[2026-08-18T15:51:40Z · sase-pt.2] SECRET UPDATED: SASE_RELEASE_TOKEN updated_at is now 2026-08-18T15:36:13Z (was 2026-08-18T14:25:10Z through the three failed post-secret Publish runs). No org/pypi-env secret. No PR yet. Pushing a fourth trigger now that GitHub recorded a real secret write.

[2026-08-18T15:54:18Z · sase-pt.2] TOKEN GOOD: trigger 46dc0d3 (docs: note that the sase 0.17 floor is not on PyPI yet) after SASE_RELEASE_TOKEN updated_at=2026-08-18T15:36:13Z. Publish run 32157090448 succeeded; release job 12s, build/install-smoke/publish skipped as expected (no release_created). release-please opened PR #1 chore(master): release 0.2.0 (https://github.com/sase-org/sase-research-artifacts/pull/1), matching option A. PR Title check green. CI run 32157115551 still in progress (check 3.12/3.13). Not merging. Watching PR CI before close. epic-symbols: none for sase-pt.2.

[2026-08-18T16:11:15Z · sase-pt.2--1] CI FAIL then FIX: PR #1 CI run 32157115551 failed both check 3.12 and 3.13 at just test — not a 401. Six tests/test_provider_specs.py cases used bare use: research / research-highlights; sase master now requires plugin prefixes (missing_use_prefix / KeyError). Pushed test: require plugin-prefixed use keys against sase master. Local just check: 32 passed. Waiting for Publish to restage PR #1 and for PR Title + CI to go green. Not merging.

[2026-08-18T16:13:16Z · sase-pt.2--1] REBASED RP BRANCH: release-please Publish 32158773518 succeeded (release job 13s) but left PR #1 unchanged because the test: commit does not change the 0.2.0 changelog. Rebased release-please branch onto 0bebbcf and force-pushed 551b738 so PR CI can see the prefix fix. New PR Title 32159066267 SUCCESS. New PR CI 32159066201 queued. Still not merging.

[2026-08-18T16:20:11Z · sase-pt.2--2] Trigger 46dc0d3 on origin/master after SASE_RELEASE_TOKEN updated_at=2026-08-18T15:36:13Z. Publish run 32157090448 succeeded (release job 12s; build/install-smoke/publish skipped, no release_created). Token is good; release-please opened PR #1 chore(master): release 0.2.0 (https://github.com/sase-org/sase-research-artifacts/pull/1), matching option A, label autorelease: pending. First PR CI 32157115551 failed just test (not 401) on bare use: research / research-highlights; prefix fix 0bebbcf (test: require plugin-prefixed use keys against sase master) landed on master and the RP branch was rebased to 551b738. PR Title 32159066267 SUCCESS; rebased PR CI 32159066201 green (check 3.12 5m1s, check 3.13 5m49s). Did not merge. epic-symbols: none.

## Dependencies

- **Depends on:** [sase-pt.1](sase-pt.1.md) ✓ · ⧖ 2026-08-18
- **Blocks:** [sase-pt.3](sase-pt.3.md) ✓ · ⧖ 2026-08-18

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:13s][1] | Classify bead type of an agent lane that started a wait monitor (zero-weight monitor research) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.13s/README.md

<!-- sase:referenced-by:end -->
