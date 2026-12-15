# Bead: sase-e6 — Store both prompt renderings and linkify xprompt references

[Bead Pages](../README.md) / sase-e6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.rs](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.rs/README.md) · **Assignee:** `sase-e6.land`
**Created:** 2026-08-02 09:22:20 EDT · **Closed:** 2026-08-05 15:26:14 EDT
**Plan:** [202608/stored\_prompt\_duality.md](https://github.com/sase-org/sase--plans/blob/main/202608/stored_prompt_duality.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/stored_prompt_duality.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/stored_prompt_duality.md

<!-- sase:links:end -->

## Description

Every SASE agent chat markdown file and every published prompt archive entry stores both the unrendered XPrompt prompt and the rendered agent prompt, and every resolvable xprompt reference inside an unrendered prompt renders as a Markdown hyperlink to the hosted file that defines it, including chezmoi-managed definitions when `use_chezmoi: true`.

## Notes

[2026-08-02T16:39:00Z · sase-e7.land] DISCOVERED ISSUE: `just check` fails at the 'lint (symvision)' step on current master (reproduces with zero unrelated changes, verified via git stash while implementing sase-e7's canonical_search_body_integration plan): `--epic-symbol 'sase-e6(XpromptSourceRecord)': symbol 'XpromptSourceRecord' is already properly used. Remove this unnecessary --epic-symbol entry.` This whitelist entry was added by sase-e6.3 (Justfile _lint-symvision recipe, ~line 273) and Symvision now reports it as stale/unnecessary, blocking just check for every agent on master. Needs removal of that --epic-symbol entry (all call sites) plus a symvision rerun, likely as part of sase-e6.6 or the sase-e6 land agent's post-close Symvision cleanup.

[2026-08-02T17:00:20Z · sase-e8.land] DISCOVERED ISSUE (resolved by sase-e8 land agent): the Justfile symvision invocation still carried --epic-symbol 'sase-e6(XpromptSourceRecord)' after e6.4 (commit e6624e324) gave the symbol a real non-test consumer. Symvision hard-failed every 'just check' in this repo with "symbol 'XpromptSourceRecord' is already properly used. Remove this unnecessary --epic-symbol entry." I removed the stale entry while landing sase-e8; 'just symvision' is now clean with no epic-symbol entries. No action needed at sase-e6 close beyond re-checking if a later phase reintroduces one.

[2026-08-02T17:38:11Z · sase-e9.land] DISCOVERED ISSUE: Fresh reproduction from the sase-e9 land audit on master f55b79787 after just install: just check passes Python/Markdown formatting, keep-sorted, Ruff, mypy, pyscripts, and changelog, then Symvision rejects --epic-symbol 'sase-e6(XpromptSourceRecord)' because the symbol is already properly used. This confirms the stale entry remains on current master despite the earlier e6/e8 notes; remove it in the owning active epic before its close.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-e6.1](sase-e6.1.md) | Rust xprompt-source wire and reference link rewriting | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e6.2](sase-e6.2.md) | Launch-time capture of xprompt definition provenance | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e6.3](sase-e6.3.md) | Hosted URL resolution for xprompt definitions | ✓ closed | small | 2026-08-02 | 1 | 1 |
| [sase-e6.4](sase-e6.4.md) | Chat markdown stores both prompt renderings | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e6.5](sase-e6.5.md) | Prompt archive stores both prompt renderings | ✓ closed | medium | 2026-08-02 | 1 | 1 |
| [sase-e6.6](sase-e6.6.md) | Read surfaces, docs, and end-to-end verification | ✓ closed | small | 2026-08-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-e6: Store both prompt renderings and linkify xprompt references [closed]"]
    n1["sase-e6.1: Rust xprompt-source wire and reference link rewriting [closed]"]
    n2["sase-e6.2: Launch-time capture of xprompt definition provenance [closed]"]
    n3["sase-e6.3: Hosted URL resolution for xprompt definitions [closed]"]
    n4["sase-e6.4: Chat markdown stores both prompt renderings [closed]"]
    n5["sase-e6.5: Prompt archive stores both prompt renderings [closed]"]
    n6["sase-e6.6: Read surfaces, docs, and end-to-end verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-e6.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.1/README.md) | [sase-e6.1](sase-e6.1.md) | 1 |
| [bbugyi200.athena.sase-e6.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.2/README.md) | [sase-e6.2](sase-e6.2.md) | 1 |
| [bbugyi200.athena.sase-e6.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.3/README.md) | [sase-e6.3](sase-e6.3.md) | 1 |
| [bbugyi200.athena.sase-e6.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.4/README.md) | [sase-e6.4](sase-e6.4.md) | 1 |
| [bbugyi200.athena.sase-e6.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.5/README.md) | [sase-e6.5](sase-e6.5.md) | 1 |
| [bbugyi200.athena.sase-e6.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.6/README.md) | [sase-e6.6](sase-e6.6.md) | 1 |
| [bbugyi200.athena.sase-e6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-e6.land/README.md) | [sase-e6](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@4d83afb`](https://github.com/sase-org/sase-core/commit/4d83afbb71b45ac4a7bd2865a55204f593ee69e9) | feat(core): add xprompt provenance link rewriting | [sase-e6.1](sase-e6.1.md) | 2026-08-02 09:43:25 EDT |
| sase | [`cb90eaf`](https://github.com/sase-org/sase/commit/cb90eaf00a707a32fa7cea009e719df7cdd4cb43) | feat(xprompt): capture definition provenance at launch | [sase-e6.2](sase-e6.2.md) | 2026-08-02 10:33:02 EDT |
| sase | [`e309358`](https://github.com/sase-org/sase/commit/e30935808ba50079c927c2c54130c4b155b9d0e1) | feat(xprompt): resolve hosted URLs for captured definition provenance | [sase-e6.3](sase-e6.3.md) | 2026-08-02 11:17:15 EDT |
| sase | [`f578c0a`](https://github.com/sase-org/sase/commit/f578c0aa4e1cdd699ce9fb715ce59fcea89cb93e) | feat(prompt-archive): store rendered prompts and link xprompts | [sase-e6.5](sase-e6.5.md) | 2026-08-02 11:54:16 EDT |
| sase | [`e6624e3`](https://github.com/sase-org/sase/commit/e6624e324e7857a1967757c8b22984ff7d49b4a8) | feat(history): store both prompt renderings in chats | [sase-e6.4](sase-e6.4.md) | 2026-08-02 12:09:29 EDT |
| sase | [`e3ca2c1`](https://github.com/sase-org/sase/commit/e3ca2c11c53040a67e50010e683f270efc1c624a) | feat: expose stored prompt renderings | [sase-e6.6](sase-e6.6.md) | 2026-08-02 14:43:36 EDT |
