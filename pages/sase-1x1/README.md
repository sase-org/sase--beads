# Bead: sase-1x1 — Add type: Question to 3-question.yml once the Question org issue type exists

[Bead Pages](../README.md) / sase-1x1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.90.plan--code` · **Size:** small
**Created:** 2026-12-11 10:45:25 EST

## Description

\## Bug

- **Location:** `.github/ISSUE_TEMPLATE/3-question.yml`

The Question form ships without its `type: Question` line because the `Question` org issue type does not exist yet and could not be created in-turn (`gh api --method POST /orgs/sase-org/issue-types` fails: Not Found, needs admin:org scope, which the token lacks and must not be fetched via interactive refresh).

Repro: `gh api orgs/sase-org/issue-types --jq '.[].name'` lists only Task, Bug, Feature. Once an org admin creates the `Question` type at https://github.com/organizations/sase-org/settings/issue-types (name `Question`, purple, description 'A question about SASE, including a take on a design decision'), add the `type: Question` line back to `3-question.yml` (mirroring `type: Bug` / `type: Feature` in the sibling forms) and re-run the check-jsonschema validation.

Impact: until then, Question issues arrive with the `question` label but no native type badge.

---

\## Bug

- **Location:** `.github/ISSUE_TEMPLATE/3-question.yml`

gh api orgs/sase-org/issue-types lists only Task, Bug, Feature; POST to create Question fails without admin:org

## Lineage

```mermaid
flowchart TD
    n0["sase-1x1: Add type: Question to 3-question.yml once the Question org issue type exists [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.90.plan--1][1] | confirm Question-type follow-up bead exists before finalizing chooser turn | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.90.plan.md

<!-- sase:referenced-by:end -->
