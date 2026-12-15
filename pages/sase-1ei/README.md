# Bead: sase-1ei — sase-research-artifacts 0.3.0 cannot publish: published-minimum smoke pins sase==0.17.2, a version sase will never release

[Bead Pages](../README.md) / sase-1ei

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1e3.land` · **Size:** small
**Created:** 2026-10-01 19:28:59 EDT · **Closed:** 2026-10-15 11:00:23 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16p][1] | sase-16p tracks publishing the pending sase release (0.18.0); the plugin's floor must move to that version before it can publish |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16p/README.md

<!-- sase:links:end -->

## Description

Found by the sase-1e3 land agent on 2026-10-01 while checking the release phase (sase-1e3.11), which proposed merging the sase-research-artifacts release PR. This was not caused by sase-1e3: the sase>=0.17.2 floor predates the epic (pyproject comment, c9f41f3 and earlier).

Release PR #2 (`chore(master): release 0.3.0`) merged, and tag v0.3.0 plus its GitHub release exist. PyPI still shows 0.2.0, because Publish run 36936311149 failed in `install-smoke-published-minimum`:

    uv pip install ... "sase==0.17.2" "sase-core-rs==0.35.0" dist/*.whl
    error: Because there is no version of sase==0.17.2 ...

Root cause: pyproject.toml declares `sase>=0.17.2`. The published-minimum smoke (publish.yml:166/179) and tests/test_ci_install_contract.py:21 (`PUBLISHED_MINIMUM_SASE = "sase==0.17.2"`) pin that version exactly. But sase's manifest is 0.17.1 and its pending release-please PR (#299) is `release 0.18.0`, so sase 0.17.2 will never exist on PyPI. This publish lane is therefore unpublishable by construction, not just waiting on a release.

Remedy: move the floor, the published-minimum pins, and the contract test to the sase version that actually ships next (0.18.0, once sase-16p's release lands). Then publish the plugin, either through a new release PR or with the `publish_existing` workflow_dispatch on v0.3.0 once the pins resolve. This includes the #research/audio xprompt and the research_swarm audio stage from sase-1e3.9.

---

\## Bug

- **Location:** `sase-research-artifacts pyproject.toml (sase>=0.17.2), .github/workflows/publish.yml:166,179, tests/test_ci_install_contract.py:21`

gh run view 36936311149 -R sase-org/sase-research-artifacts --log-failed -> install-smoke-published-minimum: 'there is no version of sase==0.17.2'; curl pypi sase -> latest 0.17.1; gh pr list -R sase-org/sase -> #299 chore(master): release 0.18.0

sase-research-artifacts 0.3.0 (#research/audio, swarm audio stage) is not installable from PyPI; plugin updates stay on 0.2.0

## Notes

[2026-10-15T15:00:23Z · 7t] Moved the plugin floor to sase>=0.18.0, extracted tests/wheel_smoke.py for both lanes, and rewrote install-smoke-published-minimum to install sase==0.18.0 with --resolution lowest-direct plus sase-core-rs>=0.35.0. Local simulation of the committed publish.yml run blocks (sase 0.18.0 wheel from origin/release-please--branches--master, plugin wheel from this tree) resolved sase 0.18.0 and sase-core-rs 0.40.0, passed Assert published floors, printed WHEEL_CONTRACT_OK, and refused sase==0.17.1 and sase-core-rs==0.34.73. just test-wheel and sase tool run check passed. Remaining publish waits on sase 0.18.0 (sase-1kx) and a human merge of the plugin release PR.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ei: sase-research-artifacts 0.3.0 cannot publish: published-minimum smoke pins sase==0.17.2, a version sase will never release [closed]"]
```
