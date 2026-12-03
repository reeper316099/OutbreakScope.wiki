# Benchmarking

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [bench/results/go-core.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/go-core.json)
- [bench/results/rounds/go-1.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/go-1.json)
- [bench/results/rounds/go-2.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/go-2.json)
- [bench/results/rounds/go-3.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/go-3.json)
- [bench/results/rounds/js-1.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/js-1.json)
- [bench/results/rounds/js-2.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/js-2.json)
- [bench/results/rounds/js-3.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/js-3.json)
- [bench/run-rounds.sh](https://github.com/reeper316099/OutbreakScope/blob/main/bench/run-rounds.sh)
- [docs/go-port/phase-1-deterministic-core.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-1-deterministic-core.md)
- [go/cmd/bench/main.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/bench/main.go)

</details>



## Purpose and Scope

This page provides an overview of the benchmarking framework used to evaluate performance, numerical parity, and speed gains between the Go and TypeScript numerical cores in OutbreakScope. The benchmarking suite (`bench/`) runs standardized workloads across both runtimes, tracks alternating rounds under background system load, and analyzes app-level metrics. 

As a parent page, this document outlines the high-level architecture of the harness and results. For deep technical details, see the child pages:
- [Benchmark Harnesses](7.1-Benchmark-Harnesses)
- [Benchmark Results and Interpretation](7.2-Benchmark-Results-and-Interpretation)

---

## Benchmarking Architecture Overview

The OutbreakScope benchmarking pipeline measures performance across deterministic ODE solves, stochastic ensemble simulations, MCMC fitting pipelines, and heavy CSV data imports. It compares execution times and ensures numerical consistency between the JavaScript implementation and the high-performance Go backend ([go/internal/sim](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/sim)).

```mermaid
graph TD
  A["bench/run-rounds.sh"] -->|Alternating Rounds| B["bench/js/core.bench-run.ts"]
  A -->|Alternating Rounds| C["go/cmd/bench/main.go"]
  B --> D["bench/results/js-core.json"]
  C --> E["bench/results/go-core.json"]
  D --> F["bench/results/rounds/"]
  E --> F
  
  classDef default stroke:#333,fill:none;
```
*Sources: [bench/run-rounds.sh:1-13](https://github.com/reeper316099/OutbreakScope/blob/main/bench/run-rounds.sh#L1-L13), [go/cmd/bench/main.go:1-60](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/bench/main.go#L1-L60)*

---

## 7.1. Benchmark Harnesses

The benchmark harness is split between a Node/Vitest runner for the TypeScript core and a standalone Go binary ([go/cmd/bench/main.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/bench/main.go)) for the Go core. They execute standardized benchmark workloads (B1 through B5) covering deterministic solves, stochastic ensembles, fitting, and data ingestion.

For details on the benchmark scripts, Vitest configurations, and alternating round runners, see [Benchmark Harnesses](7.1-Benchmark-Harnesses).

*Sources: [go/cmd/bench/main.go:55-209](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/bench/main.go#L55-L209), [bench/run-rounds.sh:1-13](https://github.com/reeper316099/OutbreakScope/blob/main/bench/run-rounds.sh#L1-L13)*

---

## 7.2. Benchmark Results and Interpretation

Results are stored as JSON files under [bench/results](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results), including round-by-round comparisons ([bench/results/rounds](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds)) to mitigate system noise and background load variations. Digest metrics (such as peak infectious counts, major outbreak counts, and convergence diagnostics) verify that both language cores produce mathematically identical epidemiological output while quantifying speedups.

For a full breakdown of how to read the JSON results, digest metrics for determinism checks, and the measured Go-vs-JS performance gains, see [Benchmark Results and Interpretation](7.2-Benchmark-Results-and-Interpretation).

*Sources: [bench/results/go-core.json:1-64](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/go-core.json#L1-L64), [bench/results/rounds/go-1.json:1-19](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds/go-1.json#L1-L19)*

---
