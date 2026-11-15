# Workers and Concurrency

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [src/shared/types.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts)

</details>



OutbreakScope offloads heavy numerical tasks—such as stochastic ensemble simulations, parameter optimization, and Markov Chain Monte Carlo (MCMC) sampling—from the main renderer thread to background Web Workers [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32). This architecture ensures that the user interface remains responsive, maintaining smooth 60fps interactions even during intensive computational workloads. Worker communication relies on strict typed message contracts defined in shared types [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40).

---

## 4.1. Ensemble Worker and Client

Stochastic simulations require running numerous realizations of epidemic models (such as Gillespie or chain-binomial trajectories) to capture variability and fizzle probabilities [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32). The ensemble worker ([src/workers/ensemble.worker.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/workers/ensemble.worker.ts)) handles sharding these runs across available worker threads. The UI interacts with these workers through an ensemble client wrapper that manages thread lifecycles, dispatches requests, aggregates partial results into unified `EnsembleData` structures, and performs handshakes via a `workerPing` mechanism to verify worker responsiveness.

For complete technical details on sharding algorithms, result aggregation, and message contracts, see [Ensemble Worker and Client](4.1-Ensemble-Worker-and-Client).

Sources: [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32), [src/shared/types.ts:81-92](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts#L81-L92)

```mermaid
graph TD
    UI["Renderer UI Thread<br/>(src/main.ts)"] -->|"postMessage (EnsembleRequest)"| EC["ensembleClient"]
    EC -->|"Shard Subsets"| EW["ensemble.worker.ts"]
    EW -->|"workerPing"| PH["Handshake / Ping"]
    EW -->|"Partial Results"| EC
    EC -->|"Aggregated EnsembleData"| UI

    subgraph SimCore["Numerical Core"]
    EW --> SIM["src/sim/*"]
    end

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 4.1: Ensemble Worker Dispatch and Aggregation Flow*

Sources: [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32), [src/shared/types.ts:81-92](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts#L81-L92)

---

## 4.2. Fit and MCMC Workers

Model fitting involves a multi-stage pipeline combining deterministic optimization and probabilistic sampling. Stage-1 optimization runs inside `fit.worker.ts` using a Nelder-Mead algorithm to find maximum likelihood estimates against observed data [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32). Once optimized, multiple parallel Markov Chain Monte Carlo chains execute concurrently across dedicated instances of `mcmc.worker.ts` to explore parameter posteriors and compute convergence diagnostics like R-hat and Effective Sample Size (ESS) [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32). Communication with these workers uses discriminated request/response unions with real-time progress reporting.

For detailed information on optimization stages, worker message unions, and parallel chain management, see [Fit and MCMC Workers](4.2-Fit-and-MCMC-Workers).

Sources: [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32), [src/shared/types.ts:81-92](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts#L81-L92)

```mermaid
graph TD
    FW["fit.worker.ts<br/>(Nelder-Mead Optimization)"] -->|"Stage 1 Complete"| MCMC1["mcmc.worker.ts Chain 1"]
    FW -->|"Stage 1 Complete"| MCMC2["mcmc.worker.ts Chain 2"]
    FW -->|"Stage 1 Complete"| MCMC3["mcmc.worker.ts Chain 3"]
    FW -->|"Stage 1 Complete"| MCMC4["mcmc.worker.ts Chain 4"]
    
    MCMC1 -->|"Progress & Chain Results"| UI2["Renderer Fit UI"]
    MCMC2 -->|"Progress & Chain Results"| UI2
    MCMC3 -->|"Progress & Chain Results"| UI2
    MCMC4 -->|"Progress & Chain Results"| UI2

    classDef default fill:none,stroke:#000,stroke-width:1px;
```
*Figure 4.2: Fit Pipeline and Parallel MCMC Worker Topology*

Sources: [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32), [src/shared/types.ts:81-92](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts#L81-L92)

---
