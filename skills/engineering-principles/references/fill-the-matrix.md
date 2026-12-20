# Fill the Matrix — one clean path per supported cell

## Definition

For any capability across a support matrix (platforms, runtimes, backends), choose one tool or path that cleanly covers each supported cell and make that the documented, tooling-blessed default. Coverage of the matrix is the goal; supporting every possible tool in every cell is not.

## The Principle in One Move

Rank candidate paths by matrix coverage, lowest per-user setup, cross-platform consistency, acceptable one-time maintainer cost, and minimal support surface. Ship one blessed path per cell, expose presets rather than raw policy vectors where appropriate, and demote alternatives to a brief escape hatch (or hard-error unsupported legacy names) so users never have to evaluate three mediocre options.

## The Sharp Test

> **Does adding this second tool cover a cell of the support matrix that the first tool genuinely cannot reach?**

If both tools cover the same cell, supporting both doubles docs, checks, and drift without expanding capability.

## What This Isn't

- **Not ignoring real platform differences.** If Linux and macOS genuinely require different underlying drivers to fill their cells, each cell gets its own single blessed path.
- **Not blocking advanced users.** Users can still bring their own environment via standard upstream mechanisms; the project simply does not test, document, or recommend a menu of co-equal paths.

## Failure Mode

A setup guide lists four different installers and three container runtimes as co-equal options. Diagnostic commands print vague menus, half the combinations rot untested, and every new user spends twenty minutes choosing before running a single command.

## Generic Example

```text
Bad:  "Install dependencies with Poetry, Pipenv, PDM, or uv (your choice)."
Good: "Install dependencies with `uv sync`." (One tested path across Linux
       and macOS; `just setup` and CI both enforce it.)
```
