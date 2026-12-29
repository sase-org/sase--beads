# Bead: sase-280 — just check cannot pass in a sase checkout opened from another project's workspace

[Bead Pages](../README.md) / sase-280

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** large
**Created:** 2026-12-29 17:03:01 EST

## Description

\## Bug

- **Location:** `src/sase/main/validate_handler.py, the init repo --check step`

Open sase as an external repo from another project's workspace (sase repo open sase, from fleet), then run just validate in that checkout. The step "init repo --check" fails and asks to create ~/.sase/projects/gh_bbugyi200__fleet/repos/attachments.

It reads the sidecar list from the checkout's own sase/sase.yml, but takes the project from the path, which is the outer workspace (fleet). Clearing every SASE_* variable does not change it. The same code run from sase's own primary checkout reports that SASE is initialized.

Related, same nested checkout: _lint-symvision passes --external-repo-path sase/repos/linked/sase-bob, which does not exist there, so symvision used its cached clone (12 days old) and reported six false pragma errors. Setting SYMVISION_EXTERNAL_REPO_PATHS to a current sase-bob checkout made it pass.


Every agent that changes sase from another project gets a red gate. Following the printed advice would create a public repository for the wrong project.

## Lineage

```mermaid
flowchart TD
    n0["sase-280: just check cannot pass in a sase checkout opened from another project's workspace [open]"]
```
