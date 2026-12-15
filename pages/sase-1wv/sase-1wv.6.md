# Bead: sase-1wv.6 — Anchor the plugin architecture, fold mentors as a warning, rehome five\_layers

[Bead Pages](../README.md) / [sase-1wv](README.md) / sase-1wv.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.8p.plan` · **Assignee:** `sase-1wv.6` · **Size:** medium
**Created:** 2026-12-08 18:45:02 EST · **Closed:** 2026-12-08 19:55:30 EST
**Plan:** [202612/sase\_blog\_anchor\_fold\_cut.md](https://github.com/sase-org/sase--plans/blob/main/202612/sase_blog_anchor_fold_cut.md)

## Description

plugins: anchor everything_is_a_plugin with a corrected taxonomy and sase-github callout, fold mentors into ai_slop as the warning, and rehome five_layers_of_yaml per five_layers_to_plugin.

## Notes

[2026-12-09T00:55:12Z · sase-1wv.6] PROPOSED FOLLOW-UP: (docs) plugins.md under-describes sase-telegram — docs/reference/integrations/plugins.md "Available Plugin Packages" lists sase-telegram entry points as "CLI scripts (not pluggy entry points)", but sase-telegram's pyproject.toml has registered a `sase_config` entry point since 2f76876 (2026-09-18, "feat(receiver): register service-host proc"); `sase config layers` shows a `plugin:sase_telegram` layer contributing `service`, and `sase plugin list -j` reports `sase_config` for telegram. Add `sase_config: sase_telegram` to the table row (it is still not a pluggy hook provider).

[2026-12-09T00:55:30Z · sase-1wv.6] Applied the plugins phase via bob records update only (decision five_layers_to_plugin = yes). everything_is_a_plugin: seed -> anchor (section automation), with a verdict note citing Bryan's annotation and a ~120-150-word budget, a corrected-taxonomy note (13 entry-point groups per ENTRY_POINT_GROUPS, 7 pluggy-backed and 6 resource/command/metadata groups; sase-github and sase-research-artifacts are true plugins; sase-telegram is job scripts plus a sase_config layer, sase-nvim is editor files, sase-listen is a standalone CLI that mounts `sase listen` via sase_commands; decisions:plugin-commands mechanism; topic:sase--plugin registry with 6 cached catalog entries), a sase-github callout (core is bare-git only; fresh install `uv tool install "sase>=0.18" --with sase-github`; caveat that `--with` replaces the injected set, so use `sase plugin install github`; plugins.required pin), and a PROPOSED CLAIM. mentors: seed -> fold -> AI Slop (automation -> not_ready) as the major warning, with re-measured receipts tagged [VERIFY on publish] (~10.8K mentor-named LOC; 0 profiles in merged config; 0 MENTORS: sections across 14 .sase files; no ~/.sase/mentors dir; 0 of 10,296 indexed agents; 0 uses on all 14 Footprint surfaces; profiles gotchas/complete deleted in 21da671e2b on 2026-08-09), a link to his highlight [[ref/blogs/solving_code_review_at_anthropic#^h-dcac62073a6d]], a PROPOSED CLAIM, and the plugin-beat alternative not taken. five_layers_of_yaml: seed -> fold -> Everything is a Plugin (section automation), marked (overrides accepted Rec), with its claim checked against `sase config layers` and the Admin Center Config tab docs; mayor_vs_cockpit got a note saying its Rec carry of five_layers_of_yaml is superseded. Vault commit dbb277f67 pushed; bob records check sase_blog_zettel reports 0 errors, 0 warnings over 74 records. No sase-repo changes; no epic symbols. One PROPOSED FOLLOW-UP recorded (plugins.md omits sase-telegram's sase_config entry point).

## Dependencies

- **Depends on:** [sase-1wv.5](sase-1wv.5.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [sase-1wv.7](sase-1wv.7.md) ✓ · ⧖ 2026-12-08

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wv.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wv.land/README.md

<!-- sase:referenced-by:end -->
