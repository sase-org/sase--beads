# Bead: sase-e7 — Close the remaining canonical prompt-archive gaps in sase-dh

[Bead Pages](../README.md) / sase-e7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rt](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rt/README.md) · **Assignee:** `sase-e7.land`
**Created:** 2026-08-02 09:28:21 EDT · **Closed:** 2026-08-02 14:35:56 EDT
**Plan:** [202608/finish\_dh\_canonical\_archive.md](https://github.com/sase-org/sase--plans/blob/main/202608/finish_dh_canonical_archive.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/finish_dh_canonical_archive.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/finish_dh_canonical_archive.md

<!-- sase:links:end -->

## Description

The agents sidecar is the canonical and only home for prompt Markdown in practice as well as in principle: no supported command can write prompt Markdown into plans, prompt search reads the canonical archive, plan authors can write ordinary body bullets named after header labels, the migration command acts on the caller's own sidecar and publishes what it commits, the shipped docs and directory map match the implementation, and sase-dh is closed on verified evidence.

## Notes

[2026-08-02T16:07:08Z · s6] DISCOVERED ISSUE: During unrelated claude_coder default retarget verification, just check still fails SASE validation at plan links validate for 202607/uppercase_active_subtabs.md: invalid prompt artifact link, discontiguous or nested plan header bullets found (link-format). This is the same historical prompt/plan-link validation defect tracked by duplicate task sase-dn, but it remains reproducible after the earlier repair.

[2026-08-02T18:35:56Z · s7] VERIFIED LANDING: All five child phases were checked against final source and commit history, not only bead summaries. sase-e7.1 is present in Rust commit d7cfed8, tagged in sase-core-rs v0.17.11 and later releases, with main floor commit ef467af58 and plans label restoration f3696ca8. sase-e7.2 is present in 53b1fc037: search resolves the canonical agents archive and export --sdd is retired. sase-e7.3 is present in 7ba7ce664: migration selects the caller workspace, publishes both sidecars, handles restart states, and has focused recovery tests. sase-e7.4 is present in af0a6b818: prompt docs and the plans directory-map source describe the canonical agents archive, and the plans sidecar contains zero prompt Markdown. sase-e7.5 outcome is verified by sase-dh closed done with every descendant closed and by current source and remote history.

INTEGRATION FIX: sase-e6.5 commit f578c0aa4 added rendered sections and xprompt linkification after the canonical-search phase. Main commit 09bedcef0 now strips shared sentinel-delimited machine sections before deriving archive text, titles, and tags, and uses symmetric whitespace plus xprompt-link normalization only for cross-store comparison. Six regressions cover rendered and xprompt sections, malformed sections, wrapping, linked xprompts, and non-duplicates; the focused source suite passes 14 tests. Live stores now report 2,946 archive hits, 3,952 local hits, 30 collapsed archive/local pairs, and 6,868 combined hits, restoring the documented collapse from the prior count of zero.

VERIFICATION: `just install` succeeded. Full `just check` passed formatting, keep-sorted, Ruff, mypy, script/changelog/size/Symvision lint, SASE and committed-plan validation, and the complete test suite. Explicit `sase validate` passed all five checks. Plan links validated 3,414 files with zero errors and 523 warnings. The agents archive validated 2,946 prompts with zero errors, 16 warnings, and 2,945 legacy prompts without rendered sections. Registry-only resolution selects published sase-core-rs 0.17.13; the e7 parser feature entered in published v0.17.11.

FOLLOW-UPS: Source-free archive-project disambiguation was reproduced with a scrubbed launch environment and filed as ready small task sase-ef. No broad host-contention task was filed because the exact work already exists: lock-timeout evidence from sase-e7.1, .2, .3, and .5 was added as the fifth independent report on in-progress sase-e2; bulk-waiting, artifact-modal, and fs-watcher evidence from sase-e7.1, .3, and .4 was added as the second independent report on ready sase-ct. Ready sase-dy is already recorded as a duplicate of sase-e2, so another task would violate duplicate policy. The suite-capacity SIGKILL proposal was not filed because master contains abbeb36d9, which rewrites the integration budgets to be load-tolerant, and the full suite passed. The retry-countdown PNG proposal was not filed because master contains adfa35043, which rewrites its convergence and contention waits, and the full visual suite passed. The historical uppercase plan-link note was not filed because current plan-link and SASE validation pass and the plans source carries the restored natural label.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-e7.1](sase-e7.1.md) | Restrict plan-header parsing to the leading block | ✓ closed | medium | 2026-08-02 | 1 | 3 |
| [sase-e7.2](sase-e7.2.md) | Make every prompt interface canonical | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e7.3](sase-e7.3.md) | Make agent prompts migrate correct and durable | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e7.4](sase-e7.4.md) | Correct the directory-map asset and the prompt docs | ✓ closed | small | 2026-08-02 | 1 | 1 |
| [sase-e7.5](sase-e7.5.md) | Close out sase-dh | ✓ closed | medium | 2026-08-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-e7: Close the remaining canonical prompt-archive gaps in sase-dh [closed]"]
    n1["sase-e7.1: Restrict plan-header parsing to the leading block [closed]"]
    n2["sase-e7.2: Make every prompt interface canonical [closed]"]
    n3["sase-e7.3: Make agent prompts migrate correct and durable [closed]"]
    n4["sase-e7.4: Correct the directory-map asset and the prompt docs [closed]"]
    n5["sase-e7.5: Close out sase-dh [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-e7.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e7.1/README.md) | [sase-e7.1](sase-e7.1.md) | 3 |
| [bbugyi200.athena.sase-e7.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e7.2/README.md) | [sase-e7.2](sase-e7.2.md) | 1 |
| [bbugyi200.athena.sase-e7.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e7.3/README.md) | [sase-e7.3](sase-e7.3.md) | 1 |
| [bbugyi200.athena.sase-e7.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e7.4/README.md) | [sase-e7.4](sase-e7.4.md) | 1 |
| [bbugyi200.athena.sase-e7.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e7.5/README.md) | [sase-e7.5](sase-e7.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@d7cfed8`](https://github.com/sase-org/sase-core/commit/d7cfed84d5d7ea0584baa326f5c25abaf94a9293) | fix(plan): restrict header parsing to leading block | [sase-e7.1](sase-e7.1.md) | 2026-08-02 09:41:33 EDT |
| sase | [`53b1fc0`](https://github.com/sase-org/sase/commit/53b1fc0378c8e8b7441ce638abbc17e9af70b3fc) | feat(prompt)!: use the canonical prompt archive | [sase-e7.2](sase-e7.2.md) | 2026-08-02 10:13:30 EDT |
| sase--plans | [`sase--plans@f3696ca`](https://github.com/sase-org/sase--plans/commit/f3696ca8bd9f8ee9b9dbe8dacaf7b8d17f867ea6) | docs: restore natural artifacts body label | [sase-e7.1](sase-e7.1.md) | 2026-08-02 10:17:58 EDT |
| sase | [`7ba7ce6`](https://github.com/sase-org/sase/commit/7ba7ce664afec6308a65b998c47e6e72c444c8e2) | fix(prompts): make archive migration durable | [sase-e7.3](sase-e7.3.md) | 2026-08-02 10:24:00 EDT |
| sase | [`af0a6b8`](https://github.com/sase-org/sase/commit/af0a6b818f6b53102d81b5623079f304b253c7f4) | docs: update prompt archive docs and plans map | [sase-e7.4](sase-e7.4.md) | 2026-08-02 10:51:55 EDT |
| sase | [`ef467af`](https://github.com/sase-org/sase/commit/ef467af583d4d2c3a7ea41a78999cb3a02656030) | build(deps): require sase-core-rs 0.17.11 | [sase-e7.1](sase-e7.1.md) | 2026-08-02 10:56:51 EDT |
| sase--plans | [`sase--plans@59a81b2`](https://github.com/sase-org/sase--plans/commit/59a81b26650fa29aea559621138e051957928537) | docs: mark prompt artifact archive plan done | [sase-e7.5](sase-e7.5.md) | 2026-08-02 11:32:12 EDT |
