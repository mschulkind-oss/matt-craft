---
name: agent-friendly-stacks
description: Use when choosing a language stack, setting up a local dev or test loop, diagnosing slow or hanging tests, or picking linters and verification techniques (TDD, race detection, property testing, fuzzing, mutation testing) for a project built with coding agents.
---

# Agent-Friendly Stacks & Feedback Loops

**Last reviewed:** 2026-12-23

> [!NOTE]
> **Worked examples, not prescriptions.** Every tool, library, and language below is a concrete
> example of choosing for fast, mechanical feedback rather than a mandated stack. Pick what fits
> the problem and runtime; the invariant is that an agent can check its own work quickly and
> honestly before a human steps in.

When an engineer steers software through design, invariants, and runtime visibility instead of
line-by-line source editing, the toolchain is part of the control loop. Languages with strict
compilers, fast test runners, zero-ceremony formatters, and single-command live reload turn
ordinary checks into tight guardrails that catch agent drift automatically.

---

## 1. Cross-Language Loop Primitives

A consistent command surface keeps humans and agents running the exact same checks without
memorizing flags.

| Concern | Example pick | Why it helps the loop |
| :--- | :--- | :--- |
| Task runner | [`just`](https://github.com/casey/just) | Single entry point per repo (`just check`, `just check-ci`, `just test`, `just dev`, `just done`); no magic, works with any language. |
| Tool version pinning | [`mise`](https://mise.jdx.dev) | Pins language runtimes and small CLI tools in one `mise.toml` so local and CI checks match. |
| Multi-process local dev | [`hivemind`](https://github.com/DarthSim/hivemind) | Runs a `Procfile.dev` with clean shutdown when a dev loop needs a backend and frontend together. |

### The `just dev` Live-Reload Pattern

For any service, web app, or UI project, wire a single `just dev` recipe that:

1. Starts the complete local dev loop (backend live reload plus frontend HMR, if present).
2. Binds explicitly to `127.0.0.1` on a documented default port (overridable via env var or flag).
3. Prints the local URL clearly and shuts down cleanly on `Ctrl-C`.

Immediate visual and runtime feedback shortens the loop for both the human and the agent.

---

## 2. High-Leverage Verification Techniques

Authoring tests is cheap with agents, while catching subtle drift and concurrency bugs matters
more than ever. Pair standard unit/integration tests with stronger mechanical checks wherever
the domain warrants them:

| Technique | What it catches | Example tools |
| :--- | :--- | :--- |
| **Test-driven development (TDD)** | Unverifiable requirements and over-engineered implementations — write a failing test at the consumer boundary first, watch it fail, then implement. | Any test runner (`go test`, `cargo test`, `pytest`) |
| **Race detection (on by default)** | Data races and unsynchronized shared state in concurrent code. | `go test -race ./...`, Rust ownership + `loom` / ThreadSanitizer |
| **Property-based testing** | Edge cases and broken invariants across generated inputs instead of hand-picked examples. | [`rapid`](https://pkg.go.dev/pgregory.net/rapid) (Go), [`proptest`](https://docs.rs/proptest) (Rust), [`hypothesis`](https://hypothesis.readthedocs.io) (Python) |
| **Fuzzing** | Crashes, panics, and parser/decoder bugs on malformed inputs. | Built-in `go test -fuzz`, [`cargo-fuzz`](https://github.com/rust-fuzz/cargo-fuzz) (Rust) |
| **Mutation testing** | Weak assertions and tests that pass even when production logic is subtly broken. | [`cargo-mutants`](https://mutants.rs) (Rust), [`go-mutesting`](https://github.com/avito-tech/go-mutesting) (Go), [`mutmut`](https://mutmut.readthedocs.io) (Python) |
| **Real browser E2E** | Broken layouts, client-side state bugs, and DOM/network regressions in web UIs. | [`playwright`](https://playwright.dev) (`playwright.config.*` + `*.spec.ts`) |

Run fast targeted tests and `-race` during development; run heavier fuzzing or mutation suites on
critical parsers, state machines, and gates.

### Measure tests instead of rerunning and hoping

When setting up tests, include lightweight timing and result logging in the normal test command.
When debugging slow, hanging, or inconsistent tests, inspect that evidence and progressively
enable diagnostics that answer a specific question. A repeat run should test a hypothesis or
measure a change; a green rerun does not erase a failure.

See [test timing and tiers](references/test-timing-and-tiers.md) for worked runner commands,
bounded local history, comparable measurements, two-plane enforcement (blocking structural
anti-patterns while keeping wall/CPU budgets as rolling-window drift signals without
killing diagnostic runs mid-flight), CI duration trend mining, and suggested
fast/standard/slow test groups. These are recommendations, not mandatory budgets, reporting
lists, or a shared metrics service.

---

## 3. Worked Language Examples

### Go *(CLIs, services, daemons)*

| Concern | Example pick | Rationale |
| :--- | :--- | :--- |
| Toolchain | `go` (via `mise`) | Single static binary, fast compilation, straightforward concurrency and distribution. |
| Layout | `cmd/<name>/`, `internal/`, `go.mod` | Standard layout; add `pkg/` only when exposing a real public library API. |
| Formatter & linters | `gofmt`, `go vet ./...`, [`staticcheck`](https://staticcheck.dev) | Zero-config formatting plus static correctness checks. |
| Test runner | `go test -race ./...` | Race detector on by default in `just test` and CI. |
| Embedded SQLite | [`modernc.org/sqlite`](https://pkg.go.dev/modernc.org/sqlite) | Pure-Go SQLite — avoids CGO and `gcc` friction in CI and containers. |
| Live reload (`just dev`) | [`air`](https://github.com/air-verse/air) (`.air.toml`) | Fast rebuild-and-restart loop for Go services and embedded web UIs. |

### Rust *(systems tools, native UI, low-level performance)*

| Concern | Example pick | Rationale |
| :--- | :--- | :--- |
| Toolchain | `cargo` (via `mise`) | Strict borrow checker and type system catch whole classes of agent drift at compile time. |
| Formatter & linters | `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` | Treats lint warnings as build failures in `just check-ci`. |
| Test runner | `cargo test` | Fast unit/integration tests; pair with `proptest`, `cargo-fuzz`, or `cargo-mutants` on core logic. |

### Python *(APIs, scripting, data)*

| Concern | Example pick | Rationale |
| :--- | :--- | :--- |
| Dependencies | [`uv`](https://github.com/astral-sh/uv) | Fast, deterministic lockfiles; replaces legacy virtualenv/pip tooling. |
| Linter & formatter | [`ruff`](https://docs.astral.sh/ruff/) | One fast tool covering linting, import sorting, and formatting. |
| Type checker | [`basedpyright`](https://docs.basedpyright.com) | Strict-by-default static typing with clear error messages. |
| Test runner | [`pytest`](https://pytest.org) (`pytest-asyncio`, `pytest-cov`) | Clean fixtures, async support, and coverage reporting. |
| Common libraries | [FastAPI](https://fastapi.tiangolo.com), `pydantic-settings`, `structlog`, `httpx` | Typed APIs and settings, structured logging, modern sync/async HTTP. |
| GPU / scientific | [`pixi`](https://pixi.sh) | Handles conda/CUDA dependency graphs cleanly when `uv` is not enough. |

### Node / Web

| Concern | Example pick | Rationale |
| :--- | :--- | :--- |
| Package manager | [`pnpm`](https://pnpm.io) | Fast, disk-efficient, strict dependency resolution by default. |
| Web SPA (default) | [React 19](https://react.dev) + [Vite](https://vite.dev) + [TypeScript](https://www.typescriptlang.org) (`strict: true`) | Fast HMR, strict type checking, and clean client-side builds without hand-rolled DOM plumbing. |
| Styling & tokens | [Tailwind CSS v4](https://tailwindcss.com) (`@tailwindcss/vite`, CSS-first `@theme` tokens) | Single-source design tokens in CSS without a separate config file or monolithic stylesheet sprawl. |
| UI components & feedback | [shadcn/ui](https://ui.shadcn.com) (owned-in-repo components on [Radix UI](https://www.radix-ui.com) or [Base UI](https://base-ui.com) primitives), [Lucide](https://lucide.dev) icons, [Sonner](https://sonner.emilkowal.ski) toasts | Accessible, customizable primitives owned directly in the repo rather than locked behind opaque wrapper libraries. |
| State management | [Zustand](https://zustand-demo.pmnd.rs) (client state), [TanStack Query](https://tanstack.com/query) (server state) | Minimal boilerplate with clear separation between local UI state and cached async server state. |
| Testing | [Vitest](https://vitest.dev) + [`@testing-library/react`](https://testing-library.com/docs/react-testing-library/intro/), [Playwright](https://playwright.dev) | Fast unit/component tests in Vitest paired with real-browser E2E coverage in Playwright. |
| Full-stack / mobile | [Next.js](https://nextjs.org) (SSR/full-stack web), [Expo](https://expo.dev) (mobile) | First-class TypeScript, HMR live reload, and predictable routing when SSR or native mobile is needed. |

---

## 4. Keeping Examples Fresh

Tooling choices decay over time. Anything in this skill older than 12 months should be re-checked
against current project pages and alternatives before adopting unchanged, and the review date at
the top bumped when updated.
