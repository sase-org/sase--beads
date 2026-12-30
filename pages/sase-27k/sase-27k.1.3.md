# Bead: sase-27k.1.3 — Resolve which project and checkout \`-p\` means

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.3` · **Size:** medium
**Created:** 2026-12-29 13:13:45 EST · **Closed:** 2026-12-29 16:33:20 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

target: make `-p` accept opened checkouts and `+name`, allow foreign core notes, refuse home notes with a working command, and put `-p` in every printed hint.

## Notes

[2026-12-29T20:14:58Z · sase-27k.1.3] For phase record: the temporary refusal of unregistered targets is _refuse_unrecordable_target in src/sase/memory/cli_show.py; removing it also means dropping the verb="show" branch of _target_commands in src/sase/memory/selector.py. The reader is resolve_launch_project_key in src/sase/agent/launch_project.py, and view.target (MemoryReadTarget) carries key, kind and checkout for the three row fields; it is None for the reader own project.

[2026-12-29T21:33:20Z · sase-27k.1.3] Added one resolver for sase memory read/show -p (src/sase/memory/read_target.py) and one builder for printed commands (src/sase/memory/commands.py). -p takes +name, reads the checkout this run opened before the registered one, allows foreign core notes, and refuses home notes with a working command. Verified: sase tool run check passed (run f8271cb9), including 26 new tests that paste every printed command back through the parser; also tried on the real bob-cli and sase-bob projects.

## Dependencies

- **Blocks:** [sase-27k.1.6](sase-27k.1.6.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.3/README.md) | [sase-27k.1.3](sase-27k.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`130b6f7`](https://github.com/sase-org/sase/commit/130b6f727a71db10dfb2dc22167c5b00cb0daf2c) | feat(memory): resolve which project and checkout -p reads | [sase-27k.1.3](sase-27k.1.3.md) | 2026-12-29 16:35:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.3][1] | Check for changes before closing | 2 |
| read-by | [agent:sase-27k.1.4][2] | Which target resolver helpers landed for readers to reuse | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.4/README.md

<!-- sase:referenced-by:end -->
