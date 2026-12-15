# Bead: sase-kv — Icons for every Artifacts sub-tab, required per sidecar ref config

[Bead Pages](../README.md) / sase-kv

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.z6.f2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.z6.f2.md) · **Assignee:** `sase-kv.land`
**Created:** 2026-08-13 09:16:19 EDT · **Closed:** 2026-08-13 11:15:56 EDT
**Plan:** [202608/artifacts\_tab\_icons.md](https://github.com/sase-org/sase--plans/blob/main/202608/artifacts_tab_icons.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/artifacts_tab_icons.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/artifacts_tab_icons.md

<!-- sase:links:end -->

## Description

Every Artifacts sub-tab renders a colored icon beside its name. The four fixed panes carry built-in marks, and every document-provider pane carries a mark declared as a required `ref.icon` field in its sidecar ref provider spec, so a sidecar repo chooses its own tab icon and the strip stays readable at any terminal width.

## Notes

[2026-08-13T15:15:56Z · sase-kv.land] VERIFIED all five phases at sase master 7e4ac6d7c, sase-core master f45e3b4 (v0.26.8), sase-research master 18b23d1.

CROSS-REPO LANDING (the epic's main risk) is complete. Phase sase-kv.1's note said its changes were left uncommitted in a sase-core checkout; they are in fact committed and released -- sase-core 4f8c99e 'feat(artifact-ref): require icon field in provider ref spec wire', now shipped in the v0.26.8 release tag. Phase sase-kv.4 is sase-research 379b362. The three Python phases are sase commits 2ff6a221a (.2), d6a01e583 (.3), 7e4ac6d7c (.5).

CODE READ, not just reported:
  - crates/sase_core/src/artifact_ref/provider_spec.rs:53 -- required  with no serde default, placed between kind and expansion_format; validate_tab_icon() at :194 enforces non-empty, trimmed, no control chars, <=8 chars/32 bytes, 1-2 display cells; called from validate_artifact_ref_provider_spec at :117. ARTIFACT_REF_PROVIDER_SPEC_WIRE_SCHEMA_VERSION stays 1 with the D2 CI rationale written as a comment above it, exactly as the plan required.
  - src/sase/ace/tui/widgets/panel_tab_strip.py -- PanelTab.icon, cell_len-based ranges, reflow_to_fit ladder.
  - src/sase/ace/tui/artifact_tabs.py:70 ARTIFACTS_ICONS, :313 fixed descriptors, :335 provider icon resolution via _sanitize_tab_icon with DEFAULT_DOCUMENT_TAB_ICON fallback.
  - src/sase/sidecar_ref_config.py:24 REF_ICON_CONFIG_KEY in _KNOWN_REF_CONFIG_KEYS, :398 generic mark in _default_document_spec (D3 rung 2).
  - src/sase/artifact_providers/registry.py:397 _ensure_compat_ref_provider_icon -- D3 rung 3, injects the generic mark plus a 'missing_ref_provider_icon' warning, comment-marked as removable.
  - src/sase/artifact_providers/_builtin.py:21 plan provider icon; src/sase/config/sase.schema.json sidecarRef.icon (required, since sidecarRef sets additionalProperties:false); src/sase/ace/tui/widgets/artifacts/view.py:71,100 reflow_to_fit=True and icon=descriptor.icon.

END-TO-END CHECK against the live Rust validator with the icon requirement active: sase-research's RESEARCH_REF_PROVIDER_SPEC and builtin_plan_ref_provider_spec() both validate and digest; every shipped mark is exactly one cell. The strip composes to the plan's stated goal:
  1 ◉ STITCHES │ 2 ⎇ Patches │ 3 ◈ Beads │ 4 ✎ Plans │ 5 ∴ Researchs │ 6 ▤ Files

INTEGRATION with what landed mid-epic. Commit c1c996d90 'feat(artifact-refs): expand document refs through their declared expansion format' landed between phases .3 and .5 and edits the same ref-spec surface. Verified the two features compose rather than collide: _KNOWN_REF_CONFIG_KEYS carries both keys, _default_document_spec() synthesizes both, sase.schema.json's sidecarRef declares both, builtin_plan_ref_provider_spec() declares both, and sase-research 18b23d1 added its pointer expansion_format on top of 379b362's icon without disturbing it. Checked whether expansion_format needs a compatibility shim like icon's D3 rung 3: it does not belong to this epic -- 'git log -S' shows expansion_format has been a required wire field since sase-core 3cc5af7, well before ref.icon, so the icon shim's 'plugins released before ref.icon' window is the correct and only one. No new PanelTabStrip callers appeared since the epic began, so the six pre-existing callers remain the full no-op guard set.

ISSUE CAUSED BY THIS EPIC, RESOLVED: task sase-kx (READY, filed 56m before this close by z9) reported that sase-core's icon requirement broke sase's provider specs. It was filed against sase master dc9da5576, which predates phase .3's d6a01e583 -- the exact fix. Verified and closed sase-kx: all 37 tests it named pass (tests/test_artifact_provider_registry.py, tests/test_sidecar_ref_config.py, tests/doctor/test_checks_config_repos.py, tests/agents_sync/test_referenced_by_planning.py, tests/artifact_refs/test_context.py). The pyproject floor sase-core-rs>=0.26.6,<0.27.0 is safe in both directions: a 0.26.6 core ignores the unknown field (no deny_unknown_fields), a 0.26.8 core enforces it against a Python side that always supplies it.

GATES at this HEAD, clean tree:
  just check      -> green on every lint gate (ruff, mypy, keep-sorted, pyscripts, test waits, changelog, terminology, symvision, toobig), SASE validation, committed plans, scoped tests.
  just test       -> 29539 passed, 10 skipped, 2 failed in 298.62s.
  epic's own tests-> 32 passed (test_artifact_tab_icons 8, test_panel_tab_strip_compact 7, test_artifact_provider_registry 7, test_sidecar_ref_config 10).
Both full-suite failures are pre-existing and proven not epic-caused.

THREE PROPOSED FOLLOW-UPs from child beads, every one triaged, none declined:
  1. project_handler/project_aliases fresh-interpreter circular import (proposed by .3 and .5). NOT epic-caused: 'git merge-base --is-ancestor 3e76e59fd 2ff6a221a' confirms the commit that closed the cycle predates this epic. Existing task sase-kw covers it; corroborated with +1 (now +4), contributing the 'git log -S' bisect anchor identifying 3e76e59fd as the closing edge and a third candidate fix site the bead did not have.
  2. Monitor full-suite flake test_start_monitor_promotes_a_bare_lane_and_runs_to_completion (proposed by .3 and .5). NOT epic-caused. No task created: sase-kp.land's own note on epic sase-j7 calls this 'a separate, understood claim-release race owned by epic sase-kp', and sase-kp.12's monitor_land_fixes tale scopes it, so the evidence was routed to sase-kp as a DISCOVERED ISSUE. Contributed the root cause it lacked: supervise.py writes the done marker at :350 but releases the claim at :386, so the test's _wait_for_done() returns inside an unconditional window -- 3/3 red under just test-contention, green in isolation.
  3. agents_retry_e2e visual instability (proposed by .5). NOT epic-caused: 7e4ac6d7c refreshed 213 PNG goldens and none are retry/fakey goldens (last touched by 81e7b02d6, pre-epic), the diff sits entirely in the agent-detail prompt pane, and text extracted from actual.svg confirms these frames never draw the Artifacts sub-tab strip. Corroborated canceled task sase-dc with +1 --verified-after-close, which reopened it for re-triage: its close premise was that the dedicated lane is green, and that has regressed -- 3 failed / 1 passed twice in a row through just test-visual alone, with changed_pixels 62754 vs 62862 across identical runs, which is why --sase-update-visual-snapshots cannot settle them. Deliberately did not +1 retired umbrella sase-ct.

No epic work remains.

[2026-08-13T15:16:36Z · sase-kv.land] CORRECTION to the close note: one code fragment was lost to shell quoting. The first CODE READ bullet should read:

  crates/sase_core/src/artifact_ref/provider_spec.rs:53 -- required "pub icon: String," with no serde default, placed between kind and expansion_format.

The dropped text is the field declaration itself. Everything else in that bullet, and every other line of the close note, is as written.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-kv.1](sase-kv.1.md) | Required \`ref.icon\` in the artifact ref provider spec wire | ✓ closed | small | 2026-08-13 | 1 | 1 |
| [sase-kv.2](sase-kv.2.md) | Icons, cell-accurate click ranges, and reflow-to-fit in PanelTabStrip | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [sase-kv.3](sase-kv.3.md) | Icons on Artifacts tab descriptors and in sidecar ref config | ✓ closed | medium | 2026-08-13 | 1 | 1 |
| [sase-kv.4](sase-kv.4.md) | Research sidecar ref provider icon | ✓ closed | xsmall | 2026-08-13 | 0 | 0 |
| [sase-kv.5](sase-kv.5.md) | Render icons in the Artifacts strip, then document and re-golden | ✓ closed | medium | 2026-08-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-kv: Icons for every Artifacts sub-tab, required per sidecar ref config [closed]"]
    n1["sase-kv.1: Required `ref.icon` in the artifact ref provider spec wire [closed]"]
    n2["sase-kv.2: Icons, cell-accurate click ranges, and reflow-to-fit in PanelTabStrip [closed]"]
    n3["sase-kv.3: Icons on Artifacts tab descriptors and in sidecar ref config [closed]"]
    n4["sase-kv.4: Research sidecar ref provider icon [closed]"]
    n5["sase-kv.5: Render icons in the Artifacts strip, then document and re-golden [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n5
    n3 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-kv.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kv.1/README.md) | [sase-kv.1](sase-kv.1.md) | 1 |
| [bbugyi200.athena.sase-kv.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kv.2/README.md) | [sase-kv.2](sase-kv.2.md) | 1 |
| [bbugyi200.athena.sase-kv.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kv.3/README.md) | [sase-kv.3](sase-kv.3.md) | 1 |
| [bbugyi200.athena.sase-kv.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-kv.5/README.md) | [sase-kv.5](sase-kv.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@4f8c99e`](https://github.com/sase-org/sase-core/commit/4f8c99e733408e3c657a4857b74185621f6c3c9c) | feat(artifact-ref): require icon field in provider ref spec wire | [sase-kv.1](sase-kv.1.md) | 2026-08-13 09:27:17 EDT |
| sase | [`2ff6a22`](https://github.com/sase-org/sase/commit/2ff6a221a11513724f7e1002aa1d4eaee6a89df1) | feat(ace): add icons, cell-accurate clicks, and fit-reflow to PanelTabStrip | [sase-kv.2](sase-kv.2.md) | 2026-08-13 09:48:12 EDT |
| sase | [`d6a01e5`](https://github.com/sase-org/sase/commit/d6a01e5833a82ed4d50335126641e7eb73339bf0) | feat(ace): add artifact tab icons | [sase-kv.3](sase-kv.3.md) | 2026-08-13 09:54:52 EDT |
| sase | [`7e4ac6d`](https://github.com/sase-org/sase/commit/7e4ac6d7cdfa80680dadea47ee459a663a28e4b0) | feat(ace): show icons in Artifacts tabs | [sase-kv.5](sase-kv.5.md) | 2026-08-13 10:42:44 EDT |
