# Bead: sase-26k — sase doctor calls healthy attachments sidecars missing because they are bare repositories

[Bead Pages](../README.md) / sase-26k

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-262.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-262.1.land/README.md) · **Size:** small
**Created:** 2026-12-28 04:19:49 EST

## Description

Proposed by phase `sase-262.1.9` (note 1) and confirmed while landing epic `sase-262.1`. The epic did not cause it.

`sase doctor -C config.sdd` reports two errors on athena, for the `attachments` and `attachments-private` sidecars: "sidecar SDD record exists but attachments clone is missing". Neither is missing. Both directories exist under `~/.sase/projects/gh_sase-org__sase/repos/`.

**Root cause.** `src/sase/doctor/checks_config_sdd.py` loops over `store.split_sidecar_roles()` and requires `(sidecar_clone / ".git").is_dir()`. Attachments stores are bare repositories on purpose, so they have no `.git` directory (`git rev-parse --is-bare-repository` prints true for both).

**Why it matters.** The check is a permanent ERROR on a healthy machine, and its advice (`sase repo init`) cannot clear it. It also hides a real missing clone.

**Suggested fix.** Accept a bare repository for the attachments roles, and look at `_sidecar_git_issues` too, which may also assume a working tree. `sase-258` is the same mistake in `sase stats project`.

---

\## Bug

- **Location:** `src/sase/doctor/checks_config_sdd.py, the split_sidecar_roles loop`

Run sase doctor -C config.sdd on athena, then ls the two paths it calls missing. Both exist and git rev-parse --is-bare-repository prints true.

## Lineage

```mermaid
flowchart TD
    n0["sase-26k: sase doctor calls healthy attachments sidecars missing because they are bare repositories [open]"]
```
