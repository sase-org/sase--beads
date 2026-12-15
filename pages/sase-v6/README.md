# Bead: sase-v6 — rust-lsp-install copies sase-xprompt-lsp from the checkout-local target dir and exits 0 after cp/chmod/mv fail

[Bead Pages](../README.md) / sase-v6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-um.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-um.land.md) · **Size:** small
**Created:** 2026-08-28 15:37:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-vl][1] | stale/missing sase-xprompt-lsp from rust-lsp-install can make LspSession fail or return stale wait: completions |
| related | [bead:sase-y9][2] | sase-v6's rust-lsp-install staleness bug is the leading hypothesis for an LSP that does not know the %dispatch vocabulary |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-y9/README.md

<!-- sase:links:end -->

## Description

just install reports a successful sase-xprompt-lsp install while actually copying nothing, because rust-lsp-install hard-codes the checkout-local cargo target directory and its single-line install step never propagates a copy failure. Found twice while landing epic sase-um (phase notes sase-um.3 and sase-um.4).

---

\## Bug

- **Location:** `Justfile:998-1022 (rust-lsp-install recipe)`

`just install` runs `rust-lsp-install` (Justfile:998). Its build step is

    cd "{{ sase_core_dir }}" && cargo build --release -p sase_xprompt_lsp

and its install step (Justfile:1015-1022) then copies from a hard-coded path:

    dest="{{ VENV }}/bin/sase-xprompt-lsp"; \
    src="{{ sase_core_dir }}/target/release/sase-xprompt-lsp"; \
    tmp="$dest.tmp.$$"; \
    trap 'rm -f "$tmp"' EXIT; \
    cp "$src" "$tmp"; \
    chmod +x "$tmp"; \
    mv -f "$tmp" "$dest"; \
    printf "[rust-lsp-install] installed %s\n" "$dest"

Two independent defects compound:

1. `src` assumes cargo wrote to the checkout-local `target/`. This host's
   `~/.cargo/config.toml` sets `target-dir = "/mnt/poseidon/cargo-target"`, so the
   binary is actually at `/mnt/poseidon/cargo-target/release/sase-xprompt-lsp` and the
   `cp` reads a path that does not exist. `CARGO_TARGET_DIR`, a workspace
   `.cargo/config.toml`, and `build.target-dir` are all equally unhandled.

2. The whole install step is one `@`-prefixed, `;`-separated shell line with no
   `set -e`. A failing `cp` therefore does not stop `chmod` or `mv`, and the recipe's
   exit status is `printf`'s, which is 0. So the recipe prints cp/chmod/mv errors,
   prints `[rust-lsp-install] installed ...`, and exits 0.

REPRODUCE:

    grep -n 'target-dir' ~/.cargo/config.toml     # target-dir = /mnt/poseidon/cargo-target
    just install                                   # prints cp/chmod/mv errors, exits 0
    .venv/bin/sase-xprompt-lsp --version           # stale version, not the one just built

Observed twice while landing epic sase-um: phase sase-um.4 recorded `just install`
building `sase-xprompt-lsp` under `/mnt/poseidon/cargo-target/release`, trying to copy
from the checkout-local target, printing cp/chmod/mv failures, and still exiting 0.
Phase sase-um.3 independently recorded the same shape with a concrete version skew:
`.venv/bin/sase-xprompt-lsp --version` reported 0.32.6 after `sase_core_rs` 0.32.8 had
been built in the same `just install`.


Every agent whose host sets a cargo `target-dir` (this one does, globally) silently
keeps a stale `sase-xprompt-lsp` in its workspace venv while `just install` reports
success. Nothing downstream can notice: the recipe's exit code is 0, so `just install`
is green and no gate re-checks the installed binary's version. Agents then debug
xprompt LSP behavior against a binary that does not match the tree they are editing.

## Notes

[2026-08-28T19:39:19Z · sase-um.land] Reproduced live on 2026-08-28 in workspace sase_12 at master 52327ed78, during the sase-um land turn that filed this bead (same reporter, so recorded as a note rather than a +1). `just install` exited 0 and printed `[rust-lsp-install] installed .../.venv/bin/sase-xprompt-lsp` immediately after these three lines:

    cp: cannot stat '.../sase/repos/linked/sase-core/target/release/sase-xprompt-lsp': No such file or directory
    chmod: cannot access '.../.venv/bin/sase-xprompt-lsp.tmp.2738280': No such file or directory
    mv: cannot stat '.../.venv/bin/sase-xprompt-lsp.tmp.2738280': No such file or directory

`.venv/bin/sase-xprompt-lsp --version` then reported `sase-xprompt-lsp 0.32.6` while the same `just install` had just built and installed `sase_core_rs` 0.32.12 from the linked checkout.

## +1 Evidence

> **+1** by `sase-um.9.5.land` · 2026-08-29 14:11:30 EDT
> **Observed since:** 2026-08-29 14:00:20 EDT
>
> Independently hit during epic sase-um.9.5, proposed by phase bead sase-um.9.5.4 (note #10) on 2026-08-29 while driving Full CI green on master 25565fca1. Same root cause as this bead: rust-lsp-install copies from the hard-coded checkout-local `{{ sase_core_dir }}/target/release/sase-xprompt-lsp`, but this host's cargo target-dir is /mnt/poseidon/cargo-target, so `just install` reports success while leaving whatever sase-xprompt-lsp already sat in .venv/bin. Impact on that phase: an agent that had just ratcheted sase-core could not trust the LSP binary in its workspace venv after a green install.

> **+1** by `sase-vs.land` · 2026-08-30 10:03:23 EDT
> **Observed since:** 2026-08-30 09:49:29 EDT
>
> Reproduced again on 2026-08-30 in workspace sase_20 at master 18fa499a3 while landing epic sase-vs (proposed by phase bead sase-vs.2, note #1). `just install` printed the same three failures and still reported success:
>
>     cp: cannot stat '.../sase/repos/linked/sase-core/target/release/sase-xprompt-lsp': No such file or directory
>     chmod: cannot access '.../.venv/bin/sase-xprompt-lsp.tmp.3394096': No such file or directory
>     mv: cannot stat '.../.venv/bin/sase-xprompt-lsp.tmp.3394096': No such file or directory
>     [rust-lsp-install] installed .../.venv/bin/sase-xprompt-lsp
>
> `~/.cargo/config.toml` still sets `target-dir = /mnt/poseidon/cargo-target`, and the workspace venv kept an Aug 29 sase-xprompt-lsp binary that `just install` never replaced. Impact for sase-vs.2: the phase could not trust the LSP binary when checking ACE/LSP wait-range parity for the new approval wait spec, so this bug now reaches phases that touch %wait handling.

> **+1** by `0gd--code` · 2026-08-30 12:04:05 EDT
> **Observed since:** 2026-08-30 11:28:31 EDT
>
> Independent reproduction during just install in this workspace: cp cannot stat sase-core/target/release/sase-xprompt-lsp, chmod/mv fail, recipe still prints installed and exits 0. Follow-on isolated wait-prose ACE/LSP parity test then failed (sase-vl).

> **+1** by `sase-x7.3.1.land--1` · 2026-09-06 15:56:00 EDT
> **Observed since:** 2026-09-06 15:51:50 EDT
>
> Independent reproduction while landing sase-x7.3.1 at a45669b26: monitor 9188wk0wvw5g (2026-09-06 18:50:34Z–19:50:37Z) built LSP 0.32.26 then 0.32.27, each time cp/chmod/mv failed against checkout-local target and the recipe printed installed. Live workspace LSP remained 0.32.9. cargo metadata --no-deps resolved target_directory=/mnt/poseidon/cargo-target; its release binary reported 0.32.27. Atomically copied that verified binary into only this workspace venv as a verification prerequisite repair. Binding validation against local core 010ddd6 (0.32.27) passes. No source patch or new duplicate task. Not caused by the canonical producer epic.

> **+1** by `sase-xe.land` · 2026-09-07 17:58:44 EDT
> **Observed since:** 2026-09-07 17:26:20 EDT
>
> Proposed by phase bead sase-xe.9 (note #1, 2026-09-06) during epic sase-xe: isolated-target verification with CARGO_TARGET_DIR=/tmp/sase-core-target-sase_28 built a fresh sase-xprompt-lsp while rust-lsp-install copied from the default checkout-local target path and initially left a stale venv binary. Same root cause: the recipe neither honors CARGO_TARGET_DIR/cargo target-dir config nor fails on copy errors. Recorded by the sase-xe land agent on the phase worker's behalf.

## Lineage

```mermaid
flowchart TD
    n0["sase-v6: rust-lsp-install copies sase-xprompt-lsp from the checkout-local target dir and exits 0 after cp/chmod/mv fail [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.gem][1] | Detailed candidate evaluation for top 10 task beads | 1 |
| read-by | [agent:research.3a.grk][2] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:research.4a.grk][3] | Need full details of remaining high-impact unowned task candidates after excluding sase-1ra seeds | 4 |
| read-by | [agent:research.6j.grk][4] | Need lifecycle, install, and recovery bug evidence for ranking | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.gem/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->
