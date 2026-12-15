# Bead: sase-it — Symvision epic-symbol bead lookup can transiently miss an existing in-progress bead

[Bead Pages](../README.md) / sase-it

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.x2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.x2.md) · **Size:** large
**Created:** 2026-08-10 10:17:12 EDT · **Closed:** 2026-08-14 10:48:21 EDT

## Previously Closed

> ↺ Closed 2026-08-10T14:57:54Z · done
>
> (none)
>
> Reopened 2026-08-12T11:53:31Z by a +1 from @bryanbugyi34@gmail.com

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o7][1] | closed task for a Symvision epic-symbol bead LOOKUP that transiently missed an existing in-progress bead. Same Justfile mechanism, opposite direction (a live bead reported as missing, rather than a closed bead's entry left behind). Keep... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

During unrelated runner-slot queue work on 2026-08-10, mandatory `just check` passed fmt, ruff, mypy, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed at lint (symvision): `Error: --epic-symbol 'sase-i8(MergeSummary)': bead 'sase-i8' not found. Remove this --epic-symbol entry.` The failure is not a stale whitelist entry: immediately afterward `SASE_SYMVISION_BEAD_STATUS_ONLY=1 tools/sase_bead show sase-i8` resolved the in-progress epic, and the exact Symvision invocation from the Justfile with `BD_COMMAND=tools/sase_bead` passed with `All public/private classes/functions are used properly!`. Investigate why the Symvision epic-symbol bead status lookup can transiently miss a bead that the same wrapper can resolve, and make the lint gate deterministic or emit a retryable diagnostic. This blocks clean unrelated `just check` runs when it recurs.

## Notes

[2026-08-10T14:57:54Z · sase-it] Verified with just install; just _lint-symvision x3; just check; and .venv/bin/pytest tests/test_sase_bead_tool.py.

[2026-08-12T12:18:46Z · ya] Third independent reproduction on 2026-08-12 while implementing plan_toast_tier_and_epic_counts.md (sase_15): after 'just install' and 'just fmt' passed, 'just check' passed fmt/ruff/mypy/pyscripts/test-waits/changelog/terminology, then Symvision failed with the same error: --epic-symbol 'sase-js(ArtifactRefKindAlias)': bead 'sase-js' not found (and the other 5 sase-js(...) entries). An immediate 'sase bead show sase-js' resolved it as IN_PROGRESS with 5 closed phases, confirming the same transient status-only lookup miss. Worked around by running symvision manually without --epic-symbol to verify my own changes had zero findings, then proceeded without editing the Justfile whitelist (bead sase-js is genuinely still active, not stale).

[2026-08-14T14:48:21Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d). sase-km: the gap is confirmed still open -- neither tools/probe_core_floor nor tools/check_sase_core_rs_bindings references any *_wire_schema_version, so a schema bump can still ship under a floor that rejects it. It is closed as preventive rather than active: the breakage it was filed for (sase-lm) is resolved, those suites pass today, and tools/validate_sase_core_rs_version now explains the dev-install window mismatch instead of failing on it. sase-it: a single transient symvision epic-symbol bead-lookup miss from 2026-08-10 that did not reproduce on the immediate retry with the identical Justfile invocation; symvision itself is an external tool, so the fix likely does not live in this repo. Re-file either with a +1 -- sase-km on the next real floor/schema mismatch, sase-it on a second transient miss.

## +1 Evidence

> **+1** by `x3` · 2026-08-10 10:23:55 EDT
>
> Independent reproduction during distinct_notification_tab_icons verification on 2026-08-10: after just install and targeted notification tests passed, just check-full passed fmt, markdown fmt, keep-sorted, ruff, mypy, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed at lint (symvision) with: Error: --epic-symbol 'sase-i8(MergeSummary)': bead 'sase-i8' not found. Remove this --epic-symbol entry. The same workspace's in-progress epic sweep resolved and showed sase-i8 immediately afterward, so this corroborates a transient status-only lookup miss rather than a stale whitelist entry.

> **+1** by `bryanbugyi34@gmail.com` · 2026-08-12 07:53:31 EDT
> **Observed since:** 2026-08-12 07:53:31 EDT
>
> Post-close reproduction on 2026-08-12 at sase fd7719cdb: after just test passed 29,002 tests, just check passed fmt, keep-sorted, ruff, mypy, pyscripts, test-waits, changelog, and terminology, then Symvision failed with Error: --epic-symbol 'sase-js(ArtifactRefKindAlias)': bead 'sase-js' not found. An immediate sase bead list --type plan --tier epic --status in_progress --format full resolved sase-js as IN_PROGRESS, confirming the same transient status-only lookup miss rather than a stale exemption.

## Lineage

```mermaid
flowchart TD
    n0["sase-it: Symvision epic-symbol bead lookup can transiently miss an existing in-progress bead [closed]"]
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-it.md) | [sase-it](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b64ed20`](https://github.com/sase-org/sase/commit/b64ed20a11efaf45ce5082b6c85ffbbbe8d0f71c) | fix: retry symvision bead status lookups | [sase-it](README.md) | 2026-08-10 10:58:38 EDT |
