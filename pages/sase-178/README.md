# Bead: sase-178 — Retire muse\_synchronous\_shell

[Bead Pages](../README.md) / sase-178

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `muse_synchronous_shell`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.1/README.md) · **Size:** small
**Created:** 2026-09-23 17:51:17 EDT · **Closed:** 2026-10-10 15:17:46 EDT

## Flag

- **Key:** `muse_synchronous_shell`
- **Remove by date:** `2026-12-22`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17h][1] | Smoke test evidence feeds the muse_synchronous_shell removal gate |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17h/README.md

<!-- sase:links:end -->

## Description

SASE launches `muse exec` with `--enable-shell-tool`. Muse then runs every command synchronously in its legacy `shell` tool, which has a hard 10-minute kill and no post-turn background wake. The Muse directive states that ceiling and the up-front monitor routing rules.

---

\## Feature flag `muse_synchronous_shell` · sunset

- **On:** SASE launches `muse exec` with `--enable-shell-tool`. Muse then runs every command synchronously in its legacy `shell` tool, which has a hard 10-minute kill and no post-turn background wake. The Muse directive states that ceiling and the up-front monitor routing rules.
- **Off:** SASE launches `muse exec` with Muse's managed `bash` tool, which backgrounds long commands and can wake the model after its turn ends. The Muse directive instead forbids ending the turn or declaring while a backgrounded command is still running.

**Remove when:** Muse runs on the legacy shell tool show no regression in task completion or model quality for several weeks, and no Muse release has dropped or changed `--enable-shell-tool`.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T19:17:46Z · sase-1jc.10] Retired by epic sase-1jc phase sase-1jc.10 (approved plan plan:202610/retire_all_feature_flags.md): muse_synchronous_shell definition removed from src/sase/feature_flags/registry.py; muse exec always passes --enable-shell-tool with the synchronous single-turn directive and 600s ceiling. Verified: tests/llm_provider/test_muse_provider_invocation.py + test_sync_ceiling.py pass (unconditional shell-tool argv, directive prefix, ceiling 600).

## Lineage

```mermaid
flowchart TD
    n0["sase-178: Retire muse_synchronous_shell [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6h--1][1] | Diagnose closed flag beads that failed check_feature_flags rule 7 after live-handoff just check | 1 |
| read-by | [agent:sase-177.1][2] | Need flag bead fields for muse_synchronous_shell registry entry | 1 |
| read-by | [agent:sase-177.land][3] | Landing sase-177: check status of related beads named in plan Landing section | 1 |
| read-by | [agent:sase-1jc.10][4] | need dossier scope for muse_synchronous_shell | 1 |
| read-by | [agent:sase-1jc.12][5] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6h.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.10/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->
