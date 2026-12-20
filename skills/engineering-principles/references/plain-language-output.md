# Plain-Language Output — write to the reader, not the codebase

## Definition

Everything software writes for a reader who is not reading its source code—CLI errors, refusals, status lines, usage text, user guides, and changelogs—must be written in that reader's terms, in complete plain sentences, naming what they can see or do next.

## The Principle in One Move

Write reader-facing output as plain prose:

1. **Reader's terms only:** Never leak internal package names, symbol names, decision IDs, or repo-relative paths the reader never touches.
2. **Complete sentences:** Include a clear subject and verb; avoid noun stacks, headline shorthand, and verbs turned into nouns.
3. **One idea per sentence:** Cut unnecessary clauses rather than compressing grammar into cryptic shorthand.
4. **Say what to do, not how it works:** Put the command or action on its own clean line; leave internal architecture for design and reference docs.

## The Sharp Test

> **Could a smart user who has never opened this repository read this message once and know what happened and what to do next?**

If understanding the message requires knowing internal jargon, code symbols, or design-doc history, rewrite it.

## What This Isn't

- **Not for internal design or reference docs.** Architecture docs, decision ledgers, and code comments are written for readers with the repository open and follow their own precision rules.
- **Not sacrificing accuracy for brevity.** A short sentence that misstates what the code actually did is worse than a two-sentence explanation that tells the truth.

## Failure Mode

A CLI prints `authz: gate_refusal on surface_slot 'default' (see internal/policy/eval.go)`—leaving the operator staring at internal vocabulary with no idea which config key they wrote wrong or what command fixes it.

## Generic Example

```text
Bad:  "cli: config_surface invalidation on slot 'runner' (see D12)"
Good: "Your config file sets 'runner' to an unknown value. Set it to 'local'
       or 'container' in config.toml, then run 'app check' again."
```
