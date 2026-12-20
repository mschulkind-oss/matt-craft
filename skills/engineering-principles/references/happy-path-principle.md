# Happy Path Principle — every stop names the next step

## Definition

A user who tries to do something should never be left stuck. When software cannot fulfill a request, it explains what is in the way and gives the concrete next step that removes it—either fixing it safely, offering one command, giving exact platform-specific instructions, or naming the owner who can act.

## The Principle in One Move

Climb the next-step ladder for every failure, refusal, validation error, empty state, and command completion, stopping at the highest rung you can honestly reach:

1. **Do it:** Fix the missing piece automatically when safe, cheap, and reversible, and state what you did (ask first when user trust is required).
2. **Offer one command:** Print a single copy-pasteable command that applies the fix.
3. **Give exact instructions:** Print the exact command or configuration line for the user's actual platform, never generic advice like "install it with your package manager."
4. **Name the owner:** When the user cannot fix it themselves, say why and name who or what can.

On success, name the likely next command. Re-verify after any repair rather than reporting green on faith, and test that every hinted command actually exists.

## The Sharp Test

> **Can the user act on this message right now, without doing any research, and reach what they originally asked for?**

If the user has to search docs, guess a package name, or figure out which command to run next, the message is a dead end and fails the test.

## What This Isn't

- **Not "never fail."** Failing loudly and early is right; the rule governs what the failure output contains, not whether the failure happens.
- **Not silent mutation.** Acting automatically (rung 1) is only valid when safe, cheap, reversible, and clearly reported.
- **Not overriding deliberate refusals.** When a design intentionally refuses an operation and explains why, naming the boundary and who can grant access satisfies the principle.

## Failure Mode

An error message prints the internal symptom (`missing dependency` or `permission denied`) and exits, forcing every user or agent to read source code or search documentation to discover the next step—or prints a stale hint naming a subcommand that no longer exists, sending them down a false path.

## Generic Example

```text
Bad:  "Error: formatter not found. Please install it for your OS."
Good: "Missing formatter 'gofmt'. Install Go for this platform:
         brew install go
       Then re-run:
         just check"
```
