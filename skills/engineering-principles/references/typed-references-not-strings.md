# Typed References, Not Strings — fail closed where it is decidable

## Definition

Cross-component references and contracts must be modeled and validated as typed values rather than unchecked strings. Any string reference that matches nothing in the resolvable universe must fail closed at the earliest point that can both decide the reference and act on the failure.

## The Principle in One Move

Separate two questions that are often collapsed under an `optional` flag:

1. **Does this name exist in the known universe?** Always fail closed on an unknown name—`optional` never excuses a typo.
2. **Is that valid component active in this context?** Only here may an explicit `optional` marker cleanly skip and report an inactive target.

Place the validation gate where both the full candidate set is known (**decidability**) and the caller can fix the mistake (**actionability**). Never downgrade a fatal typo to a silent skip because a downstream reader lacked context; move the gate upstream instead.

## The Sharp Test

> **If someone mistypes a target name by one letter, does the system fail loudly with an actionable error, or silently skip it?**

Silent skips and unvalidated string keys fail the test.

## What This Isn't

- **Not banning user-facing string names.** Config files and CLI flags naturally use strings at the input boundary; parse and validate them into closed types at the boundary before passing them inward.
- **Not refusing across genuine version skew.** When an older reader encounters a newer schema kind it cannot upgrade itself, skipping with an explicit disclosure is appropriate there while the upstream builder fails closed.

## Failure Mode

A manifest targets `provider: "cloude"` with `optional: true`. The loader silently ignores the unmatched string, the service boots without credentials, and the operator spends an hour debugging a downstream authentication failure far from the typo.

## Generic Example

```text
Bad:  if target, ok := registry[name]; ok { apply(target) } // silent no-op on typo
Good: Parse name against KnownTargets at config load; return
      "unknown target 'cloude' (known: claude, codex, gemini)" unless
      name is valid and merely inactive in this profile.
```
