# Two-loop improvement — fix today's item, then make the failure class impossible

## Definition

The separation of ongoing engineering work into **instance loops** that execute and repair
individual tasks, and **meta-loops** that inspect recurring failure shapes across runs and change
the surrounding structure so the bug class cannot recur.

## The Principle in One Move

Run two distinct loops at different cadences:

- **Instance loop:** Execute one work item, run its checks, land or close it, and recover locally
  from single faults. Optimize for throughput, isolation, and fast recovery.
- **Meta-loop:** Periodically inspect patterns *across* runs, incidents, alerts, and spend. When
  the same failure shape repeats (for example, three incidents with the same root cause or a
  disproportionate share of wasted retries), stop filing another symptom patch. Present two or
  three structural options to the owner and drive the chosen fix back into the schema, state
  machine, gate, or tooling so the failure class is eliminated.

`principle-zero` states what a structural fix is; the two-loop rule establishes the recurring
habit that finds recurring failures before they become background noise.

## The Sharp Test

> **Are we patching this failure shape for the third time, or changing the system so a fourth
> occurrence cannot happen?**

If the incident queue contains three tickets with different titles and the same underlying cause,
the instance loop is masking a missing meta-loop.

## What This Isn't

- **Not a ban on fast local fixes.** When production or a build is red, the instance loop fixes
  today's fault first so work keeps moving.
- **Not a heavyweight post-mortem for every one-off bug.** A novel defect gets fixed in the
  instance loop. The meta-loop triggers on repetition or systemic cost.
- **Not endless refactoring.** A meta-loop change must target an observed recurring failure shape
  backed by run or incident records, not speculative cleanup.
- **Not a prose-only retrospective.** A retrospective that ends with "be more careful next time"
  fails `principle-zero`; the output of a meta-loop is a concrete change to a check, contract,
  tool, or default.

## Failure Mode

**Symptom treadmill.** The instance loop gets very good at closing the same kind of ticket ten
times a month — restarting stuck jobs, re-running flaky suites, manually fixing malformed
configs. Throughput looks busy while structural debt and wasted compute quietly compound.

## Generic Example

```text
Instance loop (keeps today moving):
  - Mon: Build #104 failed on missing env var → re-run with var set.
  - Wed: Build #119 failed on missing env var → patch job config.
  - Fri: Build #131 failed on missing env var → patch second job config.

Meta-loop (triggered at 3 occurrences of the same failure shape):
  - Inspects last 30 failed builds; finds 22% were undeclared env vars.
  - Proposes structural options: (A) schema-validate required env vars in CI
    preflight, or (B) generate job manifests from one typed config.
  - Owner picks (A); preflight check lands; the failure class drops to zero.
```
