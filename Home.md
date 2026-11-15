# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/reeper316099/OutbreakScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [docs/demo.gif](https://github.com/reeper316099/OutbreakScope/blob/main/docs/demo.gif)

</details>



## Purpose and Scope

OutbreakScope is an offline-only Electron desktop application built for infectious-disease outbreak simulation and statistical data fitting [README.md:1-3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L1-L3) ([docs/ARCHITECTURE.md:7](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L7)). It provides an environment where users can choose epidemiological compartment models, define timeline-based interventions, execute deterministic or stochastic simulations, and fit parameters against real case count datasets [README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L3). 

The application operates entirely client-side with zero backend services and no runtime network connectivity [docs/ARCHITECTURE.md:7](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L7). All computations—including numerical ordinary differential equation (ODE) integration, Monte Carlo ensembles, optimization, and Markov Chain Monte Carlo (MCMC) sampling—execute locally via pure TypeScript modules and background Web Workers [docs/ARCHITECTURE.md:7](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L7), [docs/ARCHITECTURE.md:26-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L26-L32).

Sources: [README.md:1-5](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L1-L5), [docs/ARCHITECTURE.md:7-35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L7-L35)

---

## High-Level Architecture and Process Topology

The application enforces a strict multi-process security model consisting of the Electron main process, a sandboxed renderer, and dedicated background worker threads ([src/workers](https://github.com/reeper316099/OutbreakScope/blob/main/src/workers)) [docs/ARCHITECTURE.md:10-33](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L33). Communication across process and thread boundaries is mediated through typed messages and validated via Zod schemas defined in [src/shared](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared) [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40).

Diagram: OutbreakScope Process Topology and Code Mapping
```mermaid
graph TD
    Main["electron/main.ts"] -->|IPC| Preload["electron/preload.ts"]
    Preload -->|contextBridge| Renderer["src/main.ts"]
    Renderer -->|postMessage| EnsembleWorker["src/workers/ensemble.worker.ts"]
    Renderer -->|postMessage| FitWorker["src/workers/fit.worker.ts"]
    Renderer -->|postMessage| McmcWorker["src/workers/mcmc.worker.ts"]
    
    subgraph "Node Main Process"
        Main
    end
    subgraph "Renderer UI"
        Renderer
    end
    subgraph "Web Workers"
        EnsembleWorker
        FitWorker
        McmcWorker
    end
```
Sources: [docs/ARCHITECTURE.md:10-33](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L33)

The core design principle of the codebase is that the numerical simulation core ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim)) is completely pure [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35). It imports no DOM, Electron, or Node.js APIs, allowing the exact same math routines to run inside unit tests (Node), UI threads, and off-thread Web Workers [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35).

Sources: [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35)

---

## Core Subsystems and Codebase Layout

The project layout separates concerns into isolated directories, ensuring clean boundaries between platform shells, UI rendering, simulation math, and input/output handling [docs/ARCHITECTURE.md:37-50](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L37-L50).

Diagram: Codebase Subsystem Mapping
```mermaid
graph LR
    Root["OutbreakScope Root"] --> Electron["electron/"]
    Root --> Shared["src/shared/"]
    Root --> Sim["src/sim/"]
    Root --> IO["src/io/"]
    Root --> UI["src/ui/"]
    Root --> Workers["src/workers/"]
    
    Electron --> MainTS["electron/main.ts"]
    Shared --> TypesTS["src/shared/types.ts"]
    Sim --> ParamsTS["src/sim/params.ts"]
    IO --> CsvTS["src/io/csv.ts"]
    UI --> MainView["src/main.ts"]
    Workers --> EnsembleWorker["src/workers/ensemble.worker.ts"]
```
Sources: [docs/ARCHITECTURE.md:37-50](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L37-L50)

The primary folder structure includes:
- `electron/`: Manages window lifecycles, security hardening, IPC handlers, and custom `app://` protocol handling [docs/ARCHITECTURE.md:39](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L39).
- [src/shared](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared): Houses cross-boundary type definitions (`types.ts`) and validation schemas (`schemas.ts`) [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40).
- [src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim): The DOM-free numerical core containing differential equation models, integrators, stochastic engines, and fit algorithms [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35), [docs/ARCHITECTURE.md:41](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L41).
- [src/io](https://github.com/reeper316099/OutbreakScope/blob/main/src/io): Implements CSV ingestion (`csv.ts`), session management (`session.ts`), data exports (`export.ts`), and dataset loaders (`datasets.ts`) [docs/ARCHITECTURE.md:42](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L42).
- [src/ui](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui): Contains plain-DOM views, charts, and control panels [docs/ARCHITECTURE.md:44](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L44).
- [src/workers](https://github.com/reeper316099/OutbreakScope/blob/main/src/workers): Thin worker entry points executing off-thread numerical tasks [docs/ARCHITECTURE.md:43](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L43).

Sources: [docs/ARCHITECTURE.md:37-50](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L37-L50)

---

## Getting Started and Developer Workflow

Setting up the local development environment requires Node.js 22 and standard package management utilities. The repository provides standardized npm scripts for development, type-checking, testing, and production distribution builds.

For details on local setup, build configuration files ([package.json](https://github.com/reeper316099/OutbreakScope/blob/main/package.json), [tsconfig.json](https://github.com/reeper316099/OutbreakScope/blob/main/tsconfig.json), `vite.config.ts`, [vitest.config.ts](https://github.com/reeper316099/OutbreakScope/blob/main/vitest.config.ts)), and repository layout, see [Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow).

Sources: [docs/ARCHITECTURE.md:37-50](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L37-L50)

---

## Project Principles and Contribution Rules

OutbreakScope maintains strict code quality and architectural constraints. Contributions must adhere to the offline-only execution model, strict TypeScript configurations, complete removal of native pseudorandom number generators like `Math.random` (relying instead on seeded xoshiro generators), and explicit data licensing/attribution rules.

For rules regarding contributions, issue templates, and coding standards, see [Project Principles and Contribution Rules](1.2-Project-Principles-and-Contribution-Rules).

Sources: [docs/ARCHITECTURE.md:64](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L64), [README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L3)

---
