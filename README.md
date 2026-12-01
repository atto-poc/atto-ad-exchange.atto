# atto-ad-exchange.atto

Simulated ad auctions with time budgets, pacing and impression accounting.

## Proof of concept

Replay synthetic requests and verify budgets and auction outcomes.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Run a local mock auction with late and missing bids.

### Architecture
- synthetic request generator
- bid collector
- deadline timer
- auction evaluator

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Deterministic selection from valid on-time bids; bounded request latency.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Auction coordinator, mock bidder adapters, deadline scheduler, result log. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Simulate request fanout to bounded mock bidders, close at deadline, validate bid and select deterministic winner; use synthetic data, no live bidding or user tracking.

### Executable acceptance workload
Run seeded responses with timeout, invalid and tied bids; compare winner to oracle and ensure slow bidder does not delay closure.

### Formal obligations
Deadline semantics under virtual clock, winner among eligible bids and bounded requests. Document bounds, assumptions and counterexamples.

### Benchmark
Auctions/sec, p99, timeout rate and memory. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
