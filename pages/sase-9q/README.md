# Bead: sase-9q — Raw \`\<placeholder\>\` tags become prompt input arguments

[Bead Pages](../README.md) / sase-9q

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-9q.land`
**Created:** 2026-07-26 06:06:46 EDT · **Closed:** 2026-07-26 12:24:31 EDT
**Plan:** [sase/repos/plans/202607/raw\_placeholder\_inputs.md](https://github.com/sase-org/sase--plans/blob/main/sase/repos/plans/202607/raw_placeholder_inputs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/raw_placeholder_inputs.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/raw_placeholder_inputs.md

<!-- sase:links:end -->

## Description

Submitting a prompt that contains raw `<placeholder>` tags opens one page that collects a value for each unique tag (alongside any declared `input:` arguments) and substitutes them before launch, and saving that draft as a global or local xprompt turns the same tags into `text` input arguments wired into the saved body.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-9q.1](sase-9q.1.md) | Raw-placeholder rules and transforms in sase-core | ✓ closed | medium | 2026-07-26 | 1 | 1 |
| [sase-9q.2](sase-9q.2.md) | Python facade and raw-only placeholder semantics | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9q.3](sase-9q.3.md) | Unified prompt input plan and placeholder substitution | ✓ closed | small | 2026-07-26 | 0 | 1 |
| [sase-9q.4](sase-9q.4.md) | Prompt Inputs panel | ✓ closed | medium | 2026-07-26 | 1 | 1 |
| [sase-9q.5](sase-9q.5.md) | Wire collection into the prompt-bar launch path | ✓ closed | small | 2026-07-26 | 1 | 1 |
| [sase-9q.6](sase-9q.6.md) | Placeholders become xprompt input arguments | ✓ closed | medium | 2026-07-26 | 0 | 1 |
| [sase-9q.7](sase-9q.7.md) | Documentation, help popup, and end-to-end check | ✓ closed | small | 2026-07-26 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-9q: Raw `&lt;placeholder&gt;` tags become prompt input arguments [closed]"]
    n1["sase-9q.1: Raw-placeholder rules and transforms in sase-core [closed]"]
    n2["sase-9q.2: Python facade and raw-only placeholder semantics [closed]"]
    n3["sase-9q.3: Unified prompt input plan and placeholder substitution [closed]"]
    n4["sase-9q.4: Prompt Inputs panel [closed]"]
    n5["sase-9q.5: Wire collection into the prompt-bar launch path [closed]"]
    n6["sase-9q.6: Placeholders become xprompt input arguments [closed]"]
    n7["sase-9q.7: Documentation, help popup, and end-to-end check [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-9q.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9q.1/README.md) | [sase-9q.1](sase-9q.1.md) | 1 |
| [bbugyi200.athena.sase-9q.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9q.2/README.md) | [sase-9q.2](sase-9q.2.md) | 1 |
| [bbugyi200.athena.sase-9q.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9q.4/README.md) | [sase-9q.4](sase-9q.4.md) | 1 |
| [bbugyi200.athena.sase-9q.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9q.5/README.md) | [sase-9q.5](sase-9q.5.md) | 1 |
| [bbugyi200.athena.sase-9q.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-9q.7/README.md) | [sase-9q.7](sase-9q.7.md) | 1 |
| [bbugyi200.athena.sase-9q.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-9q.land.md) | [sase-9q](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@61f4162`](https://github.com/sase-org/sase-core/commit/61f41627ec1e56730e2b3ae542c292b6ac57ca2b) | feat(editor): add raw placeholder transforms (sase-9q.1) | [sase-9q.1](sase-9q.1.md) | 2026-07-26 06:25:10 EDT |
| sase | [`aedbb6b`](https://github.com/sase-org/sase/commit/aedbb6b07ad73fb4c61c4c02db2e0d3e71d8029f) | feat(xprompt): add raw placeholder facade (sase-9q.2) | [sase-9q.2](sase-9q.2.md) | 2026-07-26 07:06:51 EDT |
| sase | [`73269f8`](https://github.com/sase-org/sase/commit/73269f8e47a788be43ec5d2c6f5ebd5768a6b345) | feat: add prompt input plan for raw placeholders (sase-9q.3) | [sase-9q.3](sase-9q.3.md) | 2026-07-26 07:38:49 EDT |
| sase | [`5654ed2`](https://github.com/sase-org/sase/commit/5654ed2bd7a19bafb60f42730de84038c699617b) | feat(xprompt): convert placeholders to input arguments (sase-9q.6) | [sase-9q.6](sase-9q.6.md) | 2026-07-26 07:49:49 EDT |
| sase | [`1106561`](https://github.com/sase-org/sase/commit/11065612bcdb544d9f1e41036b9f23d9ad950898) | feat(tui): add unified prompt inputs panel (sase-9q.4) | [sase-9q.4](sase-9q.4.md) | 2026-07-26 08:29:13 EDT |
| sase | [`2ce0f95`](https://github.com/sase-org/sase/commit/2ce0f956da2facb017cfcb5f1874388fb10e2b5c) | feat(tui): collect prompt inputs on prompt-bar submit (sase-9q.5) | [sase-9q.5](sase-9q.5.md) | 2026-07-26 08:53:37 EDT |
| sase | [`a397e5b`](https://github.com/sase-org/sase/commit/a397e5b6bef5c0d46749bb8e47c8c9ed6b1a856c) | docs: document raw placeholder prompt inputs (sase-9q.7) | [sase-9q.7](sase-9q.7.md) | 2026-07-26 10:52:23 EDT |
| sase | [`f5f30f9`](https://github.com/sase-org/sase/commit/f5f30f91e6f5c76b02d58b371d64761910448e39) | feat(ace): honor xprompt placeholder argument toggle (sase-9q) | [sase-9q](README.md) | 2026-07-26 12:28:25 EDT |
| sase--plans | [`sase--plans@3f89ac9`](https://github.com/sase-org/sase--plans/commit/3f89ac9e8acc0496c69ef4e1cbf8eb2e90140ada) | chore(plans): mark raw placeholder epic complete (sase-9q) | [sase-9q](README.md) | 2026-07-26 12:37:52 EDT |
