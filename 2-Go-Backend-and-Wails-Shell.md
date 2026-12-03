# Go Backend and Wails Shell

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [go/app.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go)
- [go/build/appicon.png](https://github.com/reeper316099/OutbreakScope/blob/main/go/build/appicon.png)
- [go/cmd/buildfrontend/main.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/buildfrontend/main.go)
- [go/frontend/wailsjs/go/models.ts](https://github.com/reeper316099/OutbreakScope/blob/main/go/frontend/wailsjs/go/models.ts)
- [go/go.mod](https://github.com/reeper316099/OutbreakScope/blob/main/go/go.mod)
- [go/go.sum](https://github.com/reeper316099/OutbreakScope/blob/main/go/go.sum)
- [go/main.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go)

</details>



## Purpose and Scope

OutbreakScope is structured as a native Go desktop application utilizing [Wails](https://wails.io) to wrap a system web view hosting a TypeScript frontend [docs/ARCHITECTURE.md:1-3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L1-L3). There is no Node.js runtime or Electron process at runtime; the Go backend manages window lifecycles, native dialogs, secure headers, and concurrent numerical computations via strongly-typed bindings [docs/ARCHITECTURE.md:3](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L3), [go/main.go:1-3](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L1-L3).

As a parent page, this section provides a high-level architectural overview of the Go backend and Wails integration. For granular technical details, consult the child pages:
- [Application Lifecycle, Windows, and Menu](2.1-Application-Lifecycle-Windows-and-Menu)
- [Wails Bindings and Frontend Bridge](2.2-Wails-Bindings-and-Frontend-Bridge)
- [Security Model](2.3-Security-Model)
- [Concurrent Compute Bridge](2.4-Concurrent-Compute-Bridge)

---

## Architectural Topology

The application divides responsibilities between the native Go process (handling system integration, file IO, and parallel math) and the web view renderer (executing DOM rendering, charts, and single-scenario deterministic solving) [docs/ARCHITECTURE.md:8-28](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L28).

```mermaid
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:2px;

    subgraph sub_GoBackend["Go Backend Process"]
        Main["main.go"] --> WailsRun["wails.Run(...)"]
        WailsRun --> App["app.go (App struct)"]
        WailsRun --> Compute["compute.go (Compute struct)"]
        Main --> Shell["internal/shell"]
    end

    subgraph sub_AssetServer["Asset Server & Bridge"]
        Assets["embed.FS (frontend/dist)"] --> Headers["shell.Headers(next)"]
        Shim["outbreakscope-shim.js"] --> WailsBindings["wailsjs/go/main/App & Compute"]
    end

    subgraph sub_WebView["Operating System Web View"]
        Renderer["src/main.ts"] --> Shim
    end

    Renderer -->|Wails IPC Bindings| App
    Renderer -->|Async Job Dispatch| Compute
    Headers -->|CSP & Security Policy| Renderer

    Title["Go Backend and Wails Integration Topology"]
```
*Sources: [docs/ARCHITECTURE.md:8-19](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L8-L19), [go/main.go:43-97](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L43-L97), [go/app.go:38-44](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go#L38-L44)*

---

## 2.1 Application Lifecycle, Windows, and Menu

The application starts in [go/main.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go), where `main()` configures the Wails application window, initializes single-instance locking (`com.reeper316099.outbreakscope`), and loads persisted window geometries via `shell.LoadWindowState` [go/main.go:43-80](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L43-L80). Environment variables such as `OUTBREAKSCOPE_HIDDEN=1` and `OUTBREAKSCOPE_USER_DATA` control automated test execution and configuration paths [go/main.go:31-47](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L31-L47). Native application menus and OS-specific dock/tray behaviors are wired directly during startup [go/main.go:70](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L70).

For detailed implementation specifics, see [Application Lifecycle, Windows, and Menu](2.1-Application-Lifecycle-Windows-and-Menu).

*Sources: [go/main.go:31-97](https://github.com/reeper316099/OutbreakScope/blob/main/go/main.go#L31-L97), [go/app.go:104-120](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go#L104-L120)*

---

## 2.2 Wails Bindings and Frontend Bridge

The frontend communicates with the Go backend through generated Wails TypeScript bindings ([go/frontend/wailsjs](https://github.com/reeper316099/OutbreakScope/blob/main/go/frontend/wailsjs)) [docs/ARCHITECTURE.md:15](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L15). The `App` struct defined in [go/app.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go) exposes core host functions including `OpenFile`, `SaveFile`, `OpenExternal`, and `GetAppInfo` [go/app.go:38-90](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go#L38-L90). A startup shim (`outbreakscope-shim.js`) establishes `window.outbreakscope` to bridge native capabilities safely into the TypeScript UI layer [docs/ARCHITECTURE.md:17](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L17).

For detailed implementation specifics, see [Wails Bindings and Frontend Bridge](2.2-Wails-Bindings-and-Frontend-Bridge).

*Sources: [docs/ARCHITECTURE.md:15-18](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L15-L18), [go/app.go:38-90](https://github.com/reeper316099/OutbreakScope/blob/main/go/app.go#L38-L90)*

---

## 2.3 Security Model

Security is enforced at the asset server and shell layers [docs/ARCHITECTURE.md:12](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L12). [go/internal/shell](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/shell) injects strict Content-Security-Policy headers with `connect-src 'none'`, disallowing arbitrary external network connections [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35). File dialog inputs, save paths, and external URL openings are strictly validated against allowlists and size boundaries [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35). Build tags such as `testhooks` isolate test automation hooks from production release builds [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35).

For detailed implementation specifics, see [Security Model](2.3-Security-Model).

*Sources: [docs/ARCHITECTURE.md:12](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L12), [docs/ARCHITECTURE.md:35](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L35)*

---

## 2.4 Concurrent Compute Bridge

Heavy numerical workloads—such as stochastic simulation ensembles and MCMC/Nelder-Mead fit optimizations—are offloaded from the web view to background Go goroutines implemented in [go/compute.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/compute.go) [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L11), [docs/ARCHITECTURE.md:23](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L23). These routines manage cancellation tokens and emit progress events back to the TypeScript client, replacing legacy web-worker models with native concurrency [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L11).

For detailed implementation specifics, see [Concurrent Compute Bridge](2.4-Concurrent-Compute-Bridge).

*Sources: [docs/ARCHITECTURE.md:11](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L11), [docs/ARCHITECTURE.md:23](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L23), [go/compute.go:1-50](https://github.com/reeper316099/OutbreakScope/blob/main/go/compute.go#L1-L50)*

---
