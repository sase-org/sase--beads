# Bead: sase-ts — Agent catalog derive\_patch() reports disabled/archived project keys as patch names, so the shipped patch: query key lies

[Bead Pages](../README.md) / sase-ts

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tj.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-tj.land.md) · **Size:** medium
**Created:** 2026-08-25 14:57:12 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

`derive_patch()` excludes only *currently enabled* project keys from the Agent
catalog's `patch` field, so a disabled, archived, or differently-keyed project's
name is reported to users as a patch name. The shipped `patch:` query key (Agents
pane and `sase agent search`) therefore returns confidently wrong answers for
those rows.

`known_project_keys()` (`src/sase/agents/catalog/_derive.py:87`) builds its
exclusion set from `list_project_records(sase_projects_dir())`, adding each
record's `project_name` and `aliases`. `derive_patch()` (same file, line 110)
then returns the first of `meta_patch`/`cl_name` that is not in that set. Any
project key absent from the live enabled inventory survives the filter.

Measured on this machine at master e5989fd28: of 289 catalog rows carrying a
`patch` value across 89 distinct values, four values are project-key-shaped
rather than patch names, and `gh_bbugyi200__dotfiles` alone accounts for 7 rows
while `gh_sase-org__sase-2` accounts for 8. `known_project_keys()` returned 25
keys/aliases and contained `dotfiles` but not `gh_bbugyi200__dotfiles`, which is
exactly how that key leaks through.

The gap is already documented in `known_project_keys()`'s own docstring, which
calls it "a known, documented gap rather than a silent one" and defers the
decision. This bead is that deferred decision. Two credible remediations: source
the exclusion set from a historical project-key record rather than the enabled
inventory, or narrow `patch` to `meta_patch` only (the dismissed archive's
dedicated patch-name field) and stop deriving from `cl_name`, which the parent
epic's own measurement found is dominated by project keys (7,234 of 8,047 rows).

Proposed by phase bead sase-tj.2 (note #3) of epic sase-tj, "Artifacts Agent pane
— a queryable agent catalog with revival", and filed by that epic's land agent.
The parent epic's plan (§3.4) required the catalog phase to resolve `patch` by
measurement and "drop the field rather than ship a filter that lies"; the phase
kept the field on non-degenerate cardinality but left this correctness hole open.

---

\## Bug

- **Location:** `src/sase/agents/catalog/_derive.py:87 known_project_keys / :110 derive_patch`

Run against the live agent catalog:

\```
.venv/bin/python -c "
from collections import Counter
from sase.agents.catalog import build_agent_catalog_snapshot
from sase.agents.catalog._derive import known_project_keys
ks = known_project_keys()
s = build_agent_catalog_snapshot()
c = Counter(r.patch for r in s.rows if r.patch)
print({k: v for k, v in c.items() if k.startswith('gh_') or '__' in k})
print('gh_bbugyi200__dotfiles in known keys:', 'gh_bbugyi200__dotfiles' in ks)
"
\```

Observed at master e5989fd28: project-key-shaped patch values
`{'gh_sase-org__sase-2': 8, 'gh_bbugyi200__dotfiles': 7,
'sase_gh_sase-org__sase_recent_bug_audit_sase_fe372b13adbc_1': 1,
'gh_sase-org__sase_fix_just_tests_1': 1}`, and
`gh_bbugyi200__dotfiles in known keys: False`.

`sase agent search 'patch:gh_bbugyi200__dotfiles'` then returns rows whose only
connection to that value is that it is a project key.


The patch: query key on the Artifacts Agent pane and sase agent search returns wrong rows for any project key outside the currently enabled inventory. Measured 15 of 289 patch-carrying rows on this machine across 4 project-key-shaped values. Silent: the value looks like a legitimate patch name in the pane, the detail panel, and JSON output.

## Lineage

```mermaid
flowchart TD
    n0["sase-ts: Agent catalog derive_patch() reports disabled/archived project keys as patch names, so the shipped patch: query key lies [closed]"]
```
