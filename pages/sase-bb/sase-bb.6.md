# Bead: sase-bb.6 — Documentation, skills, and the live-store audit

[Bead Pages](../README.md) / [sase-bb](README.md) / sase-bb.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-bb.6` · **Size:** small
**Created:** 2026-07-30 10:54:03 EDT · **Closed:** 2026-07-30 16:30:26 EDT
**Plan:** [202607/spec\_artifact\_references.md](https://github.com/sase-org/sase--plans/blob/main/202607/spec_artifact_references.md)

## Description

docs: document the bead field and the ChangeSpec section, update the affected skill sources, regenerate the deployed skills, and audit both live stores with the new validators.

## Notes

[2026-07-30T20:30:26Z · sase-bb.6] Updated docs/change_spec.md and docs/beads.md plus sase_beads/sase_changespecs/sase_artifact_file skill templates; regenerated 15 provider skill files with .venv/bin/sase skill init --force --allow-dirty --no-commit; verified .venv/bin/python -m pytest tests/main/test_init_skills_sources.py -q, .venv/bin/sase skill init --check, live audits: sase bead doctor exited 0 with no artifact-reference findings while preserving existing design warnings/redundant-close notes, project.changespec_refs OK across 11 stable ProjectSpec files / 42 ChangeSpecs / 0 stored REFS, beads sidecar status clean, and just check passed.

[2026-07-30T20:31:52Z · sase-bb.6] Post-close verification: applied the 15 regenerated provider skill targets with chezmoi apply and confirmed no pending chezmoi status entries for sase_artifact_file, sase_beads, or sase_changespecs skill files; live Codex skill copies contain the new bead ref, ChangeSpec ref, and artifact --bead guidance.

[2026-07-30T20:33:22Z · sase-bb.6] Finalizer verification: just check passed, skill generation clean, live provider skill targets applied, and bead sidecar clean before code commit.

## Dependencies

- **Depends on:** [sase-bb.4](sase-bb.4.md) ✓ · ⧖ 2026-07-30
- **Depends on:** [sase-bb.5](sase-bb.5.md) ✓ · ⧖ 2026-07-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-bb.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-bb.6/README.md) | [sase-bb.6](sase-bb.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`84d47aa`](https://github.com/sase-org/sase/commit/84d47aa78bf75e88486e4ace484d782b74139fe6) | docs: document artifact reference persistence | [sase-bb.6](sase-bb.6.md) | 2026-07-30 16:34:11 EDT |
