# Bead: sase-1m4 — Published blog posts still tell readers to run bare 'uv tool install sase', which resolves to sase 0.1.0

[Bead Pages](../README.md) / sase-1m4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1le.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1le.land.md) · **Size:** xsmall
**Created:** 2026-10-16 22:54:02 EDT · **Closed:** 2026-10-26 13:49:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16p][1] | sase-16p is why bare 'uv tool install sase' resolves to 0.1.0; once 0.18 ships the floored command installs it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16p/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1le.3 (applicability, PROPOSED FOLLOW-UP note #1); triaged by the sase-1le land agent on 2026-10-16.

The documented install command is single-sourced as `uv tool install "sase>=0.18"` (tools/render_applicability, decision install_command = floor), but the two published blog posts still carry bare commands:

- `docs/blog/posts/structured-agentic-software-engineering.md` lines 328, 339, 409 (`uv tool install sase`, `uv tool install sase --with sase-github`). This launch essay is linked from the homepage footer and is part of the curated handbook PDF.
- `docs/blog/posts/why-coding-agents-need-orchestration.md` lines 93, 101, 109, 116 (bare plus `--with sase-github` / `--with sase-telegram` variants).

Today the bare command does not install a current SASE: `echo sase | uv pip compile - --python-version 3.12` resolves `sase==0.1.0` (PyPI latest is 0.17.1, which is uninstallable per sase-16p), while the floored form fails loudly with a resolver error until 0.18 ships.

Fix direction: change each bare command in those two posts to the floored form (keeping the `--with` plugin flags), or replace the fences with a link to /start/install/. Decide whether dated essays should be listed in tools/render_applicability DOCUMENTED_COMMAND_FILES so a future floor bump updates them too. Do not touch Guide pages; they already carry the generated command.

---

\## Bug

- **Location:** `docs/blog/posts/structured-agentic-software-engineering.md:328,339,409; docs/blog/posts/why-coding-agents-need-orchestration.md:93,101,109,116`

grep -n 'uv tool install sase' docs/blog/posts/*.md; then echo sase | uv pip compile - --python-version 3.12 resolves sase==0.1.0

A reader who copies the launch essay's or the orchestration post's install command gets the 2025 0.1.0 package instead of a loud resolver error, which defeats the install_command = floor decision.

## Notes

[2026-10-26T17:49:19Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified OBSOLETE. The defect's premise is gone: 'echo sase | uv pip compile - --python-version 3.12' now resolves sase==0.18.1 (0.18.x shipped, fixing sase-16p), so the bare 'uv tool install sase' in docs/blog/posts/*.md:93-409 installs current SASE. The text still lacks the >=0.18 floor, but that is now cosmetic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1m4: Published blog posts still tell readers to run bare 'uv tool install sase', which resolves to sase 0.1.0 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4q.final][1] | Check whether installability and 0.18.0 work is already tracked before recommending epic scope | 1 |
| read-by | [agent:sase-1my.5][2] | need cross-reference target for runbook doc | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4q.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1my.5/README.md

<!-- sase:referenced-by:end -->
