# Authority, not approval — real decisions for the owner, never rubber-stamps

## Definition

The rule that every operation is placed into one of three classes — **mechanical**,
**delegated**, or **owner-only** — by who holds the information required to decide, that the
owner is asked a question with real options rather than told to run a command, and that no actor
ever judges its own work.

## The Principle in One Move

Place every operation with three ordered tests. The first test that decides, decides:

1. **Mechanical:** Settled policy plus checkable recorded facts determine the outcome. The system
   acts and records the evidence; nobody is asked.
2. **Delegated:** The action is reversible or recoverable, bounded in blast radius, within existing
   policy, and recordable. The agent acts and writes an evidence packet pointing to primary
   records so a later reader can audit or reverse it.
3. **Owner-only:** The action involves irreversible loss, spending or external commitment,
   external publication, policy or risk acceptance, or ambiguous evidence. The agent asks one
   clear question stating at least two real options, their consequences and reversibility, primary
   evidence pointers, and a recommendation.

Add one structural separation: **an actor never records a verdict on its own work.** Verification
comes from a mechanical check, an independent session, or a human — never self-sign-off.

## The Sharp Test

> **If this request goes to the owner, does the owner contribute judgment or information — or only
> keystrokes?**

If there is only one sensible option, or the prompt reduces to *"please run X"*, the request is
malformed. Either automate it under a mechanical rule, delegate it with an evidence packet, or
escalate a one-time policy question that settles the whole class.

## What This Isn't

- **Not a label for scary-sounding verbs.** Irreversibility is measured against actual
  recoverability (a retained commit, a backup, a reversible state transition), not whether a
  command name sounds destructive.
- **Not "never ask the owner."** Real trade-offs, risk acceptance, external publication, and
  spending belong to the owner. Asking *only* those questions keeps the owner's attention sharp.
- **Not a duplicate of `scoped-autonomy`.** `scoped-autonomy` defines the written grant of what
  an implementer may decide alone; this card defines how operations are classified, how owner
  questions are formed, and why verification must be independent.
- **Not "ask anyway to be safe."** Reflexive confirmation trains the owner to click yes without
  reading, which weakens the gate when a real decision arrives.

## Failure Mode

**Approval-monkey governance.** An automated workflow hits a permission boundary or a routine
decision and asks the owner to type a command or bless an already-decided step. The owner adds
zero information, develops review fatigue, and eventually rubber-stamps a genuinely irreversible
change buried in the same stream.

Its companion failure is **self-certification**: the same agent session that wrote a change also
records the verdict that it meets the acceptance criteria, turning a check into a status field.

## Generic Example

```text
Malformed owner request ("please run X"):
  "Tests passed. Please run `deploy-staging --tag v1.4.2` to finish."
  → Only one sensible option; the owner contributes keystrokes, not judgment.
  → Fix: delegate staging deploys with a recorded evidence packet, or settle the
    staging-deploy policy once.

Well-formed owner question (real choice):
  "Cut v1.4.2 now with the legacy migration flag on, or hold for the v1.5 schema?"
  - Option A: Ship v1.4.2 now (reversible via rollback; carries dual-read code one release).
  - Option B: Hold 3 days and ship v1.5 clean (no dual-read; delays bugfix #412).
  - Evidence: benchmark run #88, issue #412, migration dry-run log.
  - Recommendation: Option A, unless #412 can wait until Friday.
```
