# Bead: sase-23l — Talk to a running agent through its bead

[Bead Pages](../README.md) / sase-23l

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.land`
**Created:** 2026-12-22 19:12:39 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bead_change_messages.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md

<!-- sase:links:end -->

## Description

When someone changes a bead, the agent working on it finds out at its next sase command, must read the change before it can finish, and can have its running monitor stopped on request so it starts again with the note.

## Notes

[2026-12-23T09:20:47Z · sase-23j.1.3--1] OWNER: sase-23j.1.3 is taking the TUI startup import repair, as qualify asked in note 5 on sase-23j. Scope: defer the outcome_bead_ids import in src/sase/bead/_project_store.py, cap unchanged. Master f62ea162644e6b0aa90b8bb76932c3fe123671d7 measures 11,367,334 bytes against the 11,366,949 cap, https://github.com/sase-org/sase/actions/runs/51292547695. Please do not make the same edit. New sase.bead code that the TUI app imports at startup counts against the same cap, so import it where it is used.

[2026-12-23T12:16:58Z · sase-23j.1.3--3] OWNER: sase-23j.1.3 is repairing test_the_root_agent_gets_the_shared_notice_once in tests/llm_provider/test_claude_bead_change_hook.py, added by sase-23l.8. It fails on UTC CI runners because the hook subprocess does not inherit the timezone the suite pins in process. Please do not make the same edit. A new test that compares rendered times from a subprocess should pass TZ to it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-23l.1](sase-23l.1.md) | Record who made each change and work out what is unread | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [sase-23l.10](sase-23l.10.md) | Interrupt from the Add note dialog | ✓ closed | small | 2026-12-22 | 1 | 1 |
| [sase-23l.11](sase-23l.11.md) | Prove the whole flow and document it | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.2](sase-23l.2.md) | Store what each agent session has seen | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.3](sase-23l.3.md) | Track changes and reads in every bead command | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.4](sase-23l.4.md) | Remind the agent at its next sase command | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.5](sase-23l.5.md) | Refuse to finish while changes are unread | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.6](sase-23l.6.md) | Tell the author whether the change was seen | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [sase-23l.7](sase-23l.7.md) | Give an agent one retry, then log or fail the run | ✓ closed | medium | 2026-12-22 | 1 | 2 |
| [sase-23l.8](sase-23l.8.md) | Remind Claude agents after any tool call | ✓ closed | small | 2026-12-22 | 1 | 1 |
| [sase-23l.9](sase-23l.9.md) | Stop a monitor and restart its agent with the note | ✓ closed | medium | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-23l: Talk to a running agent through its bead [in_progress]"]
    n1["sase-23l.1: Record who made each change and work out what is unread [closed]"]
    n2["sase-23l.10: Interrupt from the Add note dialog [closed]"]
    n3["sase-23l.11: Prove the whole flow and document it [closed]"]
    n4["sase-23l.2: Store what each agent session has seen [closed]"]
    n5["sase-23l.3: Track changes and reads in every bead command [closed]"]
    n6["sase-23l.4: Remind the agent at its next sase command [closed]"]
    n7["sase-23l.5: Refuse to finish while changes are unread [closed]"]
    n8["sase-23l.6: Tell the author whether the change was seen [closed]"]
    n9["sase-23l.7: Give an agent one retry, then log or fail the run [closed]"]
    n10["sase-23l.8: Remind Claude agents after any tool call [closed]"]
    n11["sase-23l.9: Stop a monitor and restart its agent with the note [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n5
    n2 -.-> n3
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n8
    n6 -.-> n10
    n6 -.-> n11
    n7 -.-> n9
    n8 -.-> n2
    n9 -.-> n11
    n10 -.-> n3
    n11 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md) | [sase-23l.1](sase-23l.1.md) | 2 |
| [bbugyi200.athena.sase-23l.10](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.10/README.md) | [sase-23l.10](sase-23l.10.md) | 1 |
| [bbugyi200.athena.sase-23l.11](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md) | [sase-23l.11](sase-23l.11.md) | 1 |
| [bbugyi200.athena.sase-23l.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md) | [sase-23l.2](sase-23l.2.md) | 1 |
| [bbugyi200.athena.sase-23l.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.3/README.md) | [sase-23l.3](sase-23l.3.md) | 1 |
| [bbugyi200.athena.sase-23l.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md) | [sase-23l.4](sase-23l.4.md) | 1 |
| [bbugyi200.athena.sase-23l.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md) | [sase-23l.5](sase-23l.5.md) | 1 |
| [bbugyi200.athena.sase-23l.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md) | [sase-23l.6](sase-23l.6.md) | 1 |
| [bbugyi200.athena.sase-23l.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.7/README.md) | [sase-23l.7](sase-23l.7.md) | 2 |
| [bbugyi200.athena.sase-23l.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md) | [sase-23l.8](sase-23l.8.md) | 1 |
| [bbugyi200.athena.sase-23l.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md) | [sase-23l.9](sase-23l.9.md) | 1 |
| [bbugyi200.athena.sase-23l.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.land/README.md) | [sase-23l](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e42b54b`](https://github.com/sase-org/sase-core/commit/e42b54b55687319710407ff078408a6bd645be57) | feat(bead): record what each agent session has seen of a bead | [sase-23l.2](sase-23l.2.md) | 2026-12-22 19:50:41 EST |
| sase-core | [`sase-core@05b7918`](https://github.com/sase-org/sase-core/commit/05b7918b79d280659bdce688f734196a29b5fb9f) | feat(bead): record who made each change and report what is unread | [sase-23l.1](sase-23l.1.md) | 2026-12-22 22:07:38 EST |
| sase | [`7381046`](https://github.com/sase-org/sase/commit/738104663e4055d4c69743cf59bf08ea6aa64ee1) | test(bead): keep event fields an older sase does not know | [sase-23l.1](sase-23l.1.md) | 2026-12-22 22:22:29 EST |
| sase | [`047d726`](https://github.com/sase-org/sase/commit/047d72602f16b5003e81ca256922695ea1aec3eb) | feat(bead): track changes and reads in every bead command | [sase-23l.3](sase-23l.3.md) | 2026-12-23 00:01:41 EST |
| sase | [`f95441e`](https://github.com/sase-org/sase/commit/f95441ebd9ab2a9cc16765984c08679d8af8e306) | feat(bead): refuse to finish while bead changes are unread | [sase-23l.5](sase-23l.5.md) | 2026-12-23 01:22:59 EST |
| sase | [`f62ea16`](https://github.com/sase-org/sase/commit/f62ea162644e6b0aa90b8bb76932c3fe123671d7) | feat(bead): remind the agent of bead changes after every sase command | [sase-23l.4](sase-23l.4.md) | 2026-12-23 03:59:38 EST |
| sase-core | [`sase-core@d471085`](https://github.com/sase-org/sase-core/commit/d471085c6bad5aa71918762507d2337ca1be6ee4) | feat(instructions): accept the bead\_change\_recovery purpose | [sase-23l.7](sase-23l.7.md) | 2026-12-23 04:51:40 EST |
| sase | [`45b09b8`](https://github.com/sase-org/sase/commit/45b09b890e47f2364e789cf505fe1dfbac8d47cc) | feat(finalizers): give an agent one more turn to read bead changes | [sase-23l.7](sase-23l.7.md) | 2026-12-23 04:53:16 EST |
| sase | [`ddb110f`](https://github.com/sase-org/sase/commit/ddb110f6956bbad42c8e94844a36406c9e536601) | feat(bead): remind Claude agents of bead changes after any tool call | [sase-23l.8](sase-23l.8.md) | 2026-12-23 06:05:06 EST |
| sase | [`44b706e`](https://github.com/sase-org/sase/commit/44b706e1fa42e27703fdc529f2a929adf95ff5db) | feat(bead): tell the author whether a bead change was seen | [sase-23l.6](sase-23l.6.md) | 2026-12-23 06:56:22 EST |
| sase | [`6e1d134`](https://github.com/sase-org/sase/commit/6e1d134fc66dbffb7be97d751d80cd2d17ad52fc) | feat(bead): stop a monitor and restart its agent with a note | [sase-23l.9](sase-23l.9.md) | 2026-12-23 08:06:37 EST |
| sase | [`7e9d4d9`](https://github.com/sase-org/sase/commit/7e9d4d992c5b74236893dc9a582a8791145d70ed) | feat(bead): stop a monitor from the Add note dialog | [sase-23l.10](sase-23l.10.md) | 2026-12-23 09:14:35 EST |
| sase | [`eccef81`](https://github.com/sase-org/sase/commit/eccef815c9c5eddedb07c84b799b0a612ba8e76d) | fix(bead): find the agent a person interrupts, and prove the whole flow | [sase-23l.11](sase-23l.11.md) | 2026-12-23 10:49:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23j.1.3--1][1] | Find who owns the startup import repair before asking for one | 1 |
| read-by | [agent:sase-23j.1.3--3][1] | Find who owns the UTC failure in test_claude_bead_change_hook.py | 1 |
| read-by | [agent:sase-23k.1.land][2] | Find the owner of the startup import budget failure before filing anything | 1 |
| read-by | [agent:sase-23l.1][3] | Need epic context and sibling phase scopes | 1 |
| read-by | [agent:sase-23l.2][4] | Parent epic context for phase 2 | 1 |
| read-by | [agent:sase-23l.4][5] | Need the epic's shared context and notes | 1 |
| read-by | [agent:sase-23l.5][6] | Need the parent epic notes and phase map | 1 |
| read-by | [agent:sase-23l.7][7] | Need parent epic status and notes | 1 |
| read-by | [agent:sase-23l.9][8] | Epic notes and phase status | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-23j.1.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23k.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.1/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.2/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.7/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.9/README.md

<!-- sase:referenced-by:end -->
