# Bead: sase-r8.9 — Publish artifact-link bead mutations and raise the floor

[Bead Pages](../README.md) / [sase-r8](README.md) / sase-r8.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-r8.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-r8.land.md) · **Assignee:** `sase-r8.9.land`
**Created:** 2026-08-20 09:42:21 EDT · **Closed:** 2026-08-20 11:33:49 EDT
**Plan:** [202608/artifact\_link\_core\_release.md](https://github.com/sase-org/sase--plans/blob/main/202608/artifact_link_core_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/artifact_link_core_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/artifact_link_core_release.md

<!-- sase:links:end -->

## Description

The artifact-link bead mutation feature is backed by a published sase-core-rs release and sase requires that release.

## Notes

[2026-08-20T15:33:49Z · sase-r8.9.land] LANDING VERIFIED 2026-08-20: reviewed the linked plan, the epic history, both child beads and every note, current sase and linked sase-core source, and the bead-tagged commits 751d60f/b2568ee/f0bc8f0/43b79bf12. Tag v0.29.5 contains the add/remove mutations and release fix; pyproject.toml and uv.lock require 0.29.5; a fresh install exposed both bindings and all 346 required bindings; the floor probe returned declared_floor=0.29.5 status=ok; focused add/remove/event/store/migrate/CLI/page/validator tests passed 47/47. Integration audit found only snippet commits f3a52bc0a and 45711984b after epic creation and before 43b79bf12; they have no artifact-link consumer or conflicting implementation, and their one formatting overlap was already absorbed by 43b79bf12. No commit landed after the epic commit, and HEAD equals origin/master. PROPOSED FOLLOW-UP from sase-r8.9.2 (Ruff F811 log_dir re-exports) was resolved in 43b79bf12 by centralizing the fixture in ACE TUI conftest, so no task was warranted. Fresh just check passed every whole-repo lint/validation gate and 530/531 selected tests; the sole unrelated suite-gate heartbeat timing flake passed immediately in isolation and was corroborated on exact task sase-qp (+2). sase-r8.9 has no epic-symbol entries.
