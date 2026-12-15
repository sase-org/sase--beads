# Bead: sase-17c — just check fails at lint (symvision): plugins\_browser split imports 4 private helpers across new modules

[Bead Pages](../README.md) / sase-17c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5y.beads\_navigation.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5y.beads_navigation.0/README.md) · **Size:** large
**Created:** 2026-09-23 18:54:10 EDT · **Closed:** 2026-09-24 13:22:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12n][1] | Earlier Rule 2 closer-dir instance for a different tool (tools/sase_bead); same gate, distinct remediation target |
| related | [bead:sase-17j][2] | Same symvision private-import error block; plugins_browser half of the output |
| related | [bead:sase-17l][3] | Same symvision error block; sase-17c is the plugins_browser half, this is the refresh-split third |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12n/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17j/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17l/README.md

<!-- sase:links:end -->

## Description

`just _lint-symvision` fails on a clean tree:

\```
Error: Private functions/classes should not be imported. Make these public if they need to be imported by non-test files!:
  _CombinedInstallOutcome in src/sase/ace/tui/modals/plugins_browser_install_previews.py
  _combined_install_message in src/sase/ace/tui/modals/plugins_browser_install_messages.py
  _install_many_skipped_message in src/sase/ace/tui/modals/plugins_browser_install_messages.py
  _source_variant_label in src/sase/ace/tui/modals/plugins_browser_install_messages.py
\```

HEAD (`ebbfbc91b`) is itself "refactor(tui): split
plugins_browser_install into focused modules under 500 lines", so the
split very likely left these private helpers imported across the new
modules -- the same pattern as sase-13l, sase-10n, and sase-zk. Observed
while verifying an unrelated Beads navigation split; that change touches
only `beads_navigation*.py` and one Beads test file, and its own modules
produce no symvision errors.

---

\## CI failure

- **Node:** `just _lint-symvision::plugins_browser private-import`

Deterministic static lint failure, not a flake: reproduced on the clean
tree via `git stash -u` (baseline `just _lint-symvision` exits 1 with
byte-identical error lines), then restored with `git stash pop`.

---

\## CI failure

- **Node:** `just _lint-symvision::plugins_browser private-import`

Deterministic static lint failure reproduced on the clean tree via git stash (byte-identical errors); unrelated Beads split adds no symvision errors.

## Notes

[2026-09-24T17:22:11Z · 0qz--code] Fixed by symvision_green_master sweep on master base b69c86a04 (uncommitted working tree): refresh _UsageRefreshProviderResult made public + submit/trigger moves, presentation helpers renamed/moved per plan Steps 1a-1c. just _lint-symvision exits 0.

## +1 Evidence

> **+1** by `sase-177.land` · 2026-09-23 19:16:22 EDT
> **Observed since:** 2026-09-23 19:06:36 EDT
>
> Independent reproduction by sase-177.land at HEAD d9f3cbd4c (clean tree): sase tool run check e23099f51ab8ac31ea1b682a66439820 fails lint (symvision) with the identical 4 private-import lines in plugins_browser_install_{previews,messages}.py. Also proposed earlier as a PROPOSED FOLLOW-UP by phase sase-177.2. Blocks every agent's just check.

> **+1** by `sase-17a.land` · 2026-09-23 20:31:29 EDT
> **Observed since:** 2026-09-23 20:22:53 EDT
>
> Independently reproduced by sase-17a.land on master 37bf26429 (and proposed earlier by sase-17a.2's PROPOSED FOLLOW-UP note): just _lint-symvision still lists _CombinedInstallOutcome, _combined_install_message, _install_many_skipped_message, _source_variant_label as cross-file private imports; byte-identical with the land agent's changes stashed. Still blocks just check before the test lane.

> **+1** by `sase-17o.land` · 2026-09-24 10:26:04 EDT
> **Observed since:** 2026-09-24 09:21:17 EDT
>
> Independent reproduction by sase-17o land (2026-09-24, master 7d2272588 + sase-17o land refactor): sase tool run check stops at lint (symvision) with the 'Private functions/classes should not be imported' list (llm_provider/usage/_refresh_*, _presentation_*, plugins_browser_install_*). Also proposed as PROPOSED FOLLOW-UP by phase sase-17o.2 (66 violations identical on clean HEAD). Blocks every agent's just check before toobig/validate/tests.

> **+1** by `sase-17m.3.1.land` · 2026-09-24 11:39:05 EDT
> **Observed since:** 2026-09-24 10:51:12 EDT
>
> Independent repro by sase-17m.3.1 land agent (proposed by phases sase-17m.3.1.3/.5/.6 as a pre-existing just check blocker) at master 77e0cfb6c (2026-09-24, sase tool run 055d3a304ad3): lint (symvision) fails with 73 private-import violations; the file set includes ace/tui/modals/plugins_browser_install_previews.py (_CombinedInstallOutcome) and plugins_browser_install_messages.py (_combined_install_message, _install_many_skipped_message, _source_variant_label).

## Lineage

```mermaid
flowchart TD
    n0["sase-17c: just check fails at lint (symvision): plugins_browser split imports 4 private helpers across new modules [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0qe.f0--1][1] | checking whether current symvision failure duplicates this task | 1 |
| read-by | [agent:sase-177.land][2] | Candidate duplicate for sase-177.2 symvision follow-up | 1 |
| read-by | [agent:sase-17a.land][3] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0qe.f0.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17a.land/README.md

<!-- sase:referenced-by:end -->
