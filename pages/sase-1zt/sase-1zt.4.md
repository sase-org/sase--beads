# Bead: sase-1zt.4 — Enable the trial through the managed rsa snippet

[Bead Pages](../README.md) / [sase-1zt](README.md) / sase-1zt.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.71.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.71.plan.md) · **Assignee:** `sase-1zt.4` · **Size:** small
**Created:** 2026-12-17 09:33:51 EST · **Closed:** 2026-12-17 12:18:17 EST
**Plan:** [202612/gem\_over\_grok.md](https://github.com/sase-org/sase--plans/blob/main/202612/gem_over_grok.md)

## Description

personal: migrate the chezmoi source after checking callers and verify the merged configuration and swarm expansion without launching agents.

## Notes

[2026-12-17T17:18:10Z · sase-1zt.4] PROPOSED FOLLOW-UP: Re-run merged-config and research-swarm expansion checks after the preceding host and plugin revisions land — current installed host rejects lead_model=@xxl as unknown.

[2026-12-17T17:18:17Z · sase-1zt.4] Updated the managed rsa snippet, removed unused Grok custom aliases and researchers bucket, migrated Antigravity macro targets; YAML parse and diff checks pass. Expansion is blocked because the installed host does not recognize @xxl yet; recorded follow-up for after host/plugin land.

## Dependencies

- **Depends on:** [sase-1zt.3](sase-1zt.3.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zt.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zt.4/README.md) | [sase-1zt.4](sase-1zt.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@48a5a91`](https://github.com/bbugyi200/dotfiles/commit/48a5a91a6f5a9db03063f9455857fb6bef07af85) | feat(config): enable rsa Gemini research trial | [sase-1zt.4](sase-1zt.4.md) | 2026-12-17 12:19:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zt.4][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zt.4/README.md

<!-- sase:referenced-by:end -->
