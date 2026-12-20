# Extension Point Design — the framework author designs the seam

## Definition

When a mechanism will be extended by authors outside the core codebase—such as plugin manifests, hook contracts, or configuration schemas—the framework author must design the extension point when building the first instance, rather than waiting for a second consumer.

## The Principle in One Move

Apply YAGNI to **internal** abstractions, where you own every caller and refactoring later is cheap. Reject YAGNI for **public extension points**, where external authors cannot wait:

1. Define the extension namespace, matching rules, and failure modes when wiring the first instance.
2. Name the capability or job being performed, never the specific first implementation.
3. Make silence mean "not participating" so existing manifests remain inert until they opt in.
4. Keep the implementation minimal—wire only the one edge you need today, on top of a clean seam.

## The Sharp Test

> **Who pays if the seam is missing: us (a local refactor), or an external author we have never met (a workaround we inherit forever)?**

If external authors pay, design the extension point now.

## What This Isn't

- **Not speculative over-engineering.** You do not build ten unused fields or five drivers; you design the contract and wire one real consumer.
- **Not a ban on waiting for internal code.** Internal helpers and transports owned by one team should still wait for the second real caller before generalizing.

## Failure Mode

The first plugin hardcodes a special-case field or implementation name (`bypass_tool_x: true`) because no general capability seam existed. Every subsequent plugin copies the workaround, turning an accidental hack into a permanent compatibility surface.

## Generic Example

```text
Wrong: Hardcoding `replaces_legacy_auth: true` for the first plugin.
Right: Defining `provides: ["auth-provider"]` on the manifest schema from day
       one, with only one implementation shipping initially.
```
