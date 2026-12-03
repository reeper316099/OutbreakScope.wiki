# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml)
- [CHANGELOG.md](https://github.com/reeper316099/OutbreakScope/blob/main/CHANGELOG.md)
- [README.md](https://github.com/reeper316099/OutbreakScope/blob/main/README.md)
- [RELEASING.md](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [docs/go-port/README.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md)
- [docs/go-port/phase-7-packaging-and-final.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-7-packaging-and-final.md)

</details>



## Purpose and Scope

OutbreakScope is an offline desktop infectious-disease outbreak simulator built with a Go backend and a TypeScript web-view frontend via [Wails](https://wails.io) [README.md:1-3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L1-L3), [docs/ARCHITECTURE.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L3). It enables users to select compartment models, define plain-language parameters, add timed timeline interventions, execute deterministic or stochastic simulations, and fit models against real case counts with statistical uncertainty [README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L3). 

The application operates entirely offline with no runtime network access, relying on system web views and Go-based core logic [README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L3), [docs/ARCHITECTURE.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L3). 

Sources: [README.md:1-5](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L1-L5), [docs/ARCHITECTURE.md:3-35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L3-L35)

---

## High-Level Architecture and Process Topology

OutbreakScope uses a Go/Wails desktop architecture [docs/ARCHITECTURE.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L3). The desktop shell is driven by a Go program (`main.go`, `app.go`) that hosts a TypeScript user interface inside the operating system's native web view [docs/ARCHITECTURE.md:8-16](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L16). Heavy numerical computations—such as stochastic Monte Carlo ensembles and optimization/MCMC fitting—execute concurrently in Go goroutines exposed through Wails bindings (`compute.go`), replacing previous web-worker implementations [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L11), [docs/go-port/README.md:15-19](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L15-L19).

Diagram: OutbreakScope Process Topology and Code Mapping
```mermaid
graph TD
    Main["main.go"] -->|WailsRuntime| App["app.go"]
    Main -->|WailsRuntime| Compute["compute.go"]
    Compute -->|Goroutines| SimCore["internal/sim"]
    App -->|FrontendBridge| WebView["frontend/dist"]
    WebView -->|shim.js| TSUI["src/main.ts"]
    
    subgraph "Go Backend"
        Main
        App
        Compute
        SimCore
    end
    subgraph "OS Web View"
        WebView
        TSUI
    end
```
Sources: [docs/ARCHITECTURE.md:8-19](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L19), [docs/go-port/README.md:15-19](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L15-L19)

The application includes dual numerical implementations in both Go ([go/internal/sim](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/sim)) and TypeScript ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim)), allowing rigorous cross-verification and deterministic parity [docs/ARCHITECTURE.md:13](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L13), [docs/ARCHITECTURE.md:25-27](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L25-L27).

Sources: [docs/ARCHITECTURE.md:13](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L13), [docs/ARCHITECTURE.md:25-27](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L25-L27)

---

## Core Subsystems and Codebase Layout

The codebase separates concerns between the Go desktop backend, shared numerical cores, and the TypeScript frontend interface [docs/ARCHITECTURE.md:8-18](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L18).

Diagram: Codebase Subsystem Mapping
```mermaid
graph LR
    Root["OutbreakScope Root"] --> GoDir["go/"]
    Root --> SrcDir["src/"]
    GoDir --> MainGo["go/main.go"]
    GoDir --> InternalSim["go/internal/sim"]
    GoDir --> InternalDataio["go/internal/dataio"]
    GoDir --> ComputeGo["go/compute.go"]
    SrcDir --> SimTS["src/sim/"]
    SrcDir --> IoTS["src/io/"]
    SrcDir --> UiTS["src/ui/"]
```
Sources: [docs/ARCHITECTURE.md:8-18](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L18)

The primary directory layout includes:
- `go/`: Contains the Wails application entry point (`main.go`), bindings (`app.go`, `compute.go`), numerical core (`internal/sim`), and data I/O layer (`internal/dataio`) [docs/ARCHITECTURE.md:8-14](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L14).
- `src/`: Houses the TypeScript view components, charts, and state management [docs/ARCHITECTURE.md:18](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L18).
- `datasets/`: Contains bundled sample epidemiological datasets and manifests [README.md:47](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L47).
- `docs/`: Holds architecture notes, model specifications, and migration history [README.md:46](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L46), [docs/go-port/README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L3).

Sources: [docs/ARCHITECTURE.md:8-18](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L18), [README.md:46-47](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L46-L47)

---

## Getting Started and Developer Workflow

Local development requires Go 1.2x, Wails, and Node 22 [README.md:17](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L17), [docs/go-port/README.md:25](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L25). Building the frontend asset bundle is handled via [go/cmd/buildfrontend](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/buildfrontend), and the desktop application is compiled using `wails build` [docs/ARCHITECTURE.md:31](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L31). 

For comprehensive instructions on setting up the environment, executing tests (`go test`, `vitest`), and running linting scripts, see [Getting Started and Developer Workflow](1.1-Getting-Started-and-Developer-Workflow).

Sources: [docs/ARCHITECTURE.md:31](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L31), [docs/go-port/README.md:25](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L25), [.github/workflows/ci.yml:19-24](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml#L19-L24)

---

## Project Principles and Contribution Rules

OutbreakScope maintains strict design principles: complete offline operation, absence of native pseudorandom number generators like `Math.random` in favor of seeded xoshiro generators, strict TypeScript configurations, and bit-for-bit numerical parity across implementations [README.md:58](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L58), [docs/ARCHITECTURE.md:27](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L27).

For guidelines on contribution workflows, issue templates, and accessibility requirements, see [Project Principles and Contribution Rules](1.2-Project-Principles-and-Contribution-Rules).

Sources: [README.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L3), [README.md:58](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L58), [docs/ARCHITECTURE.md:27](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L27)

---

## Electron to Go/Wails Migration (go-port)

OutbreakScope was originally built on Electron before being completely ported to a lightweight Go and Wails architecture in version 0.2.0/0.2.1 [README.md:17-19](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L17-L19). This migration significantly reduced bundle sizes, memory consumption, and dependency overhead while retaining full feature and mathematical parity [docs/go-port/phase-7-packaging-and-final.md:35-45](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-7-packaging-and-final.md#L35-L45).

For the detailed phased migration report, benchmarking methodology, and size/memory comparison metrics, see [Electron to Go/Wails Migration (go-port)](1.3-Electron-to-Go-Wails-Migration-go-port).

Sources: [README.md:17-19](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L17-L19), [docs/go-port/README.md:3-20](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/README.md#L3-L20), [docs/go-port/phase-7-packaging-and-final.md:35-45](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-7-packaging-and-final.md#L35-L45)

---
