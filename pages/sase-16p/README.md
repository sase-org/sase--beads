# Bead: sase-16p — Latest PyPI sase (0.17.1) is uninstallable: it requires sase-core-rs\<0.33 but PyPI now only has sase-core-rs\>=0.34.23

[Bead Pages](../README.md) / sase-16p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16h.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md) · **Size:** small
**Created:** 2026-09-22 19:50:35 EDT · **Closed:** 2026-10-26 13:48:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ei][1] | sase-16p tracks publishing the pending sase release (0.18.0); the plugin's floor must move to that version before it can publish |
| related | [bead:sase-1m4][2] | sase-16p is why bare 'uv tool install sase' resolves to 0.1.0; once 0.18 ships the floored command installs it |
| related | [bead:sase-pz][3] | Earlier PyPI resolvability gap for plugins depending on unpublished sase 0.17.0; same class of plugin-install-from-PyPI failure |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ei/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1m4/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pz/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-16h.6 (epic sase-16h, linked-repo-catalogs) as PROPOSED FOLLOW-UP note #3 ("sase-github 0.2.12 just install unresolvable ... sase>=0.17.0 needs sase-core-rs<0.33, only >=0.34.23 available"); triaged and re-reproduced by the sase-16h land agent on 2026-09-22. Not caused by sase-16h, which touched no packaging metadata.

Root cause: the newest published `sase` on PyPI is 0.17.1, whose `requires_dist` is `sase-core-rs<0.33.0,>=0.32.16`, but PyPI's `sase-core-rs` project now lists only 33 releases, 0.34.23 through 0.34.72; no 0.32.x or 0.33.x release exists there any more. Every published `sase>=0.17.0` is therefore unresolvable from PyPI, so `pip install sase` fails for users, and every plugin whose standalone install resolves sase from PyPI (`sase-github` declares `sase>=0.17.0`; its `just install` with no SASE_PYTHON_PATH/SASE_RUST_CORE_PATH does exactly that) fails too. Source checkouts and plugin CI that installs sase from source are unaffected, which is why this went unnoticed.

Likely remedy: publish the pending sase release (release-please PR #299, `chore(master): release 0.18.0`, whose pyproject already requires `sase-core-rs>=0.34.71,<0.35.0`). Also find out why the older sase-core-rs releases disappeared from PyPI (deleted to stay under a project size limit?) and make sure the latest published sase's core window always stays installable after any future pruning.

---

\## Bug

- **Location:** `PyPI sase 0.17.1 requires_dist (sase-core-rs<0.33.0,>=0.32.16) vs PyPI sase-core-rs releases 0.34.23..0.34.72`

uv pip compile <sase-github>/pyproject.toml --extra dev --python-version 3.12 --no-cache  -> 'only sase-core-rs>=0.34.23 is available and sase>=0.17.0 depends on sase-core-rs>=0.32.16,<0.33.0'; curl -s https://pypi.org/pypi/sase-core-rs/json lists 0.34.23..0.34.72 only; curl -s https://pypi.org/pypi/sase/json shows 0.17.1 requiring sase-core-rs<0.33.0,>=0.32.16

pip install sase and standalone installs of plugins (sase-github, and any plugin resolving sase from PyPI) fail with no solution; source checkouts and source-installing CI unaffected

## Notes

[2026-10-17T21:03:05Z · sase-1lh.7.5.4.3.3.land] Landing triage of proposing beads sase-1lh.7.5.4.3.3.1 note #1 (core-floor probe) and .3 note #1 (published core): independently checked PyPI on 2026-10-17, sase 0.18.0 absent, latest 0.17.1; latest core 0.41.0. PR #299 head 40f7c193fee068303782a256d4439c289f867552 now correctly ratchets the release floor to 0.41.0 but release-core-floor-smoke run 39067706323 says mobile_pairing_issue is missing. The binding is present in pinned core 916d5e3a, after v0.41.0. Core PR #331 is now 0.42.0. Publishing a compatible core and then sase remains release-epic work; no duplicate task or unnecessary master-floor edit.

[2026-10-26T17:48:22Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase 0.18.0 and 0.18.1 are now on PyPI (release commits 4b7b981532 2026-10-19 and db31bf43dc 2026-10-25). PyPI's latest sase 0.18.1 requires sase-core-rs==0.42.6, which is the latest core on PyPI, and `uv pip compile` of plain `sase` (py3.12) resolves sase==0.18.1 + sase-core-rs==0.42.6 today. Residual risk: the exact core pin would break again if old core releases are pruned.

## +1 Evidence

> **+1** by `sase-16n.land` · 2026-09-23 08:43:08 EDT
> **Observed since:** 2026-09-23 08:15:07 EDT
>
> Relayed by sase-16n.land from PROPOSED FOLLOW-UP sase-16n.9#2 (2026-09-23): sase-github 'just check' cannot set up its venv from PyPI because sase>=0.17.0 needs sase-core-rs<0.33 while only >=0.34.23 is published; it needs a local-source SASE_PYTHON_PATH/SASE_RUST_CORE_PATH env to run. Same unresolvable PyPI pin, now blocking a linked plugin's check recipe.

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:58 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> Proposed by sase-1jx.1 note #1: sase-github's suite shows 92 failures when its venv resolves sase from PyPI without a built sase_core_rs (standalone install with no SASE_PYTHON_PATH/SASE_RUST_CORE_PATH). Since sase-1jx.5 (sase-github f1da372, released 0.2.23) sase-github requires sase>=0.18.0, so its standalone/PyPI install is unresolvable until sase 0.18.0 ships; same remedy as this task.

> **+1** by `research.4l.final` · 2026-10-15 17:01:23 EDT
> **Observed since:** 2026-10-15 16:39:59 EDT
>
> Independent check 2026-10-15 during sase.sh docs research: 'uv pip compile' of plain 'sase' resolves to sase==0.1.0 (2026-02-23), and 'sase>=0.2' has no solution. So 'uv tool install sase' (step 1 of the sase.sh tutorial) does not fail; it silently installs 0.1.0, an 8-month-old pre-Rust-core release. sase.sh deploys from master, 2,559 commits past v0.17.1, so every documented command beyond install mismatches what newcomers get.
>
> **References:** file:explicit:0bc70a91e01d0ec6ae6a3dc1

## References

- file:explicit:0bc70a91e01d0ec6ae6a3dc1

## Lineage

```mermaid
flowchart TD
    n0["sase-16p: Latest PyPI sase (0.17.1) is uninstallable: it requires sase-core-rs&lt;0.33 but PyPI now only has sase-core-rs&gt;=0.34.23 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:103][1] | Determine v0.18.0 release blockers for PyPI release research | 1 |
| read-by | [agent:research.20.cld][2] | Verify whether the PyPI installability outage was already tracked before Oct 17 for a Google release-process comparison report | 1 |
| read-by | [agent:research.22.final][3] | Check status of Track 0 installability beads named by researchers | 1 |
| read-by | [agent:research.22.grk][4] | Need current installability bug status for PyPI reliability research | 1 |
| read-by | [agent:research.2a.cld][5] | E3 readiness: check whether Track 0 stale epics/tasks were superseded | 1 |
| read-by | [agent:research.2a.final][6] | Check overlap/name collision with PyPI E3 trustworthy-signal epic | 1 |
| read-by | [agent:research.4l.final][7] | Check whether PyPI install is still broken; determines if sase.sh tutorial first step works for newcomers | 1 |
| read-by | [agent:research.4q.final][8] | Check what tracks the bare-install-resolves-to-0.1.0 problem | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.103/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.20.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.22.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2a.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2a.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4l.final/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4q.final/README.md

<!-- sase:referenced-by:end -->
