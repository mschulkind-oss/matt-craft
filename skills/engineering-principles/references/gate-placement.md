# Gate Placement — put the gate where the authority changes

## Definition

A confirmation prompt, approval gate, or scope check earns its place only where authority changes hands between actors. If performing the guarded action already required at least as much authority as the gate protects, the gate is security theatre and hides the real boundary.

## The Principle in One Move

Before adding or keeping any gate, run two checks in order:

1. **The authority test:** Name what the actor must already possess to reach this gate. If that authority equals or exceeds what the gate protects, delete the gate and ask which *less-privileged* actor you were actually trying to constrain.
2. **The blast-radius test:** Bind trust to roles and blast radius rather than fixed filesystem paths. Inside a sandbox, the sandbox occupant owns the sandbox's files; trust boundaries rebind at each nesting layer.

Place one structural gate at the exact step where a lower-authority actor crosses into higher-authority capability, rather than prompting at every downstream verb.

## The Sharp Test

> **Could the actor reaching this gate already perform the guarded action by another trivial path?**

If yes, the gate adds friction without protection. Delete it or move it to the boundary where a genuinely less-privileged actor crosses.

## What This Isn't

- **Not "remove all confirmations."** Irreversible loss, external commitments, and privilege crossings still require explicit owner gates.
- **Not trusting user-editable files everywhere.** A workspace config file edited by an untrusted contributor or agent crosses an authority boundary when read by a host-side launcher, even if the host user owns the machine.

## Failure Mode

A tool prompts `"Are you sure?"` to a user who just edited their own host configuration file (which already grants shell execution), while failing to check that an untrusted workspace file cannot inject host-side commands. Reviewers see a prompt and stop looking for the real escalation path.

## Generic Example

```text
Theatre: Confirming "Allow this script to run?" after the user manually added
         the script to their own ~/.bashrc.
Real gate: Refusing to execute a repository-local hook file automatically
           when a contributor opens an untrusted checkout, until the host user
           explicitly trusts that repository.
```
