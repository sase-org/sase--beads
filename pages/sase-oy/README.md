# Bead: sase-oy — Deploy generated shell-completion scripts through chezmoi on SASE-managed machines

[Bead Pages](../README.md) / sase-oy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-oc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oc.land/README.md) · **Size:** medium
**Created:** 2026-08-17 16:10:11 EDT · **Closed:** 2026-08-24 13:27:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-om][1] | the completion_refresh_on_update flag bead; its update-time refresh rewrites the same installed scripts this task would deliver through chezmoi, so whichever lands second must reconcile the two writers. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-om/README.md

<!-- sase:links:end -->

## Description

Recorded as deliberately deferred by epic plan sase-oc (plan:202608/cli_completion.md, 'Deferred' section) and filed by that epic's land agent per the discovered-work rule. Also documented for users under docs/completion.md#deferred.

TODAY: 'sase completion install' writes the script on the machine it runs on and stamps ~/.sase/completion/stamp/<shell>.json. Nothing carries that script across SASE-managed hosts, so every new machine needs a manual install, and a script regenerated on one host never reaches the others.

SCOPE: deploy the generated scripts through src/sase/main/_init_chezmoi_deploy.py the way the other chezmoi-managed assets are, so a SASE-managed host gets a current _sase / sase / sase.fish from the dotfiles repo. Decide deliberately how this interacts with the local install path: the stamp, .zwc freshness (a chezmoi-delivered zsh script still needs zcompile on the target host), the doctor checks in src/sase/doctor/checks_completion.py, and the flagged 'sase update' refresh hook (feature flag completion_refresh_on_update, removal bead sase-om) must not fight each other over the same file.

CONSTRAINT: the chezmoi repo is a linked repo — open it with /sase_repo, never by path.

## Notes

[2026-08-17T20:10:45Z · sase-oc.land] RELATED: sase-om — the completion_refresh_on_update flag bead; its update-time refresh rewrites the same installed scripts this task would deliver through chezmoi, so whichever lands second must reconcile the two writers.

[2026-08-25T22:03:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-om

## Lineage

```mermaid
flowchart TD
    n0["sase-oy: Deploy generated shell-completion scripts through chezmoi on SASE-managed machines [closed]"]
```
