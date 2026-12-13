# Runtime evidence is human-reviewable — rich, low-noise windows into running systems

## Definition

The discipline of instrumenting running systems so an operator can diagnose behavior, performance,
and concurrency from structured, causally linked runtime evidence — without attaching a debugger
or reading source code.

## The Principle in One Move

Treat rich runtime telemetry as ordinary work, not an afterthought reserved for emergencies. Pair
every non-trivial subsystem with low-noise, queryable evidence tailored to how it fails:

- **Structured, bounded logs and event streams** with stable event names and causal IDs linking a
  request, job, or transition across components.
- **Performance and concurrency visibility** — latency distributions, queue depths, on-alarm deep
  probes, or parallel/interleaved timelines that show *how* and *why* concurrent work overlapped
  or contended.
- **Direct inspection commands** (`status`, `doctor`, `explain`, summary reports) that project
  live state cleanly for both humans and scripts.

Maximize real diagnostic signal while keeping the surface quiet during normal operation: a
verbose stream nobody can query is noise, not evidence.

## The Sharp Test

> **When this system is slow, stuck, or behaving unexpectedly, can an operator trace the causal
> chain from its recorded runtime evidence alone — without opening a source file?**

If the answer requires reading implementation code to guess what happened, or trusting a narrative
summary that cannot point to primary events, the evidence surface is incomplete.

## What This Isn't

- **Not a mandate for one specific visualization.** A parallel timeline, a flame graph, an NDJSON
  summary command, an eBPF deep probe, and a live status dashboard are all examples; pick the
  surface that exposes the subsystem's real failure modes.
- **Not "log everything at debug level."** Unstructured log firehoses hide the signal. Evidence
  must be bounded, structured, and causally linked.
- **Not a substitute for `truthful-observable-state`.** `truthful-observable-state` governs
  honesty (never collapsing "not observed" into "ok"); this card governs diagnostic depth so a
  human can actually understand *why* something happened.
- **Not only for large distributed services.** Local tools, build pipelines, and background
  daemons benefit just as much from structured traces and performance summaries — especially when
  agents make building those surfaces cheap.

## Failure Mode

**Narrative-only debugging.** A job takes ten times longer than expected or drops an event. The
logs say `"started"` and `"completed"`, with no queue wait, lock hold, or causal link between
concurrent workers. The operator is forced to open source files, add temporary print statements,
and hope the timing reproduces.

## Generic Example

```text
Weak surface (narrative only):
  12:01:02 INFO sync started
  12:01:49 INFO sync finished (47s)
  → No way to tell if network, lock contention, or disk I/O caused the 47s stall.

Human-reviewable runtime evidence:
  - Structured events carry `trace_id`, `worker_id`, `phase`, `wait_ms`, `run_ms`.
  - `tool summary --window 10m` reports p50/p95 per phase and top contended locks.
  - On-alarm probe or timeline view renders concurrent workers side by side so the
    38s serialization bottleneck on `index.lock` is obvious in five seconds.
```
