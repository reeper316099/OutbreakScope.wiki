# Electron Shell and Security

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [electron/allowlist.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/allowlist.ts)

</details>



## Purpose and Scope

This page provides a high-level overview of the OutbreakScope Electron shell, process topology, inter-process communication (IPC) boundaries, and security hardening measures. OutbreakScope operates as an offline desktop application with no runtime network access, isolating the UI renderer from Node.js APIs. 

As a parent page, this section introduces the core components of the Electron shell. For deep technical details, implementations, and configurations, refer to the child pages:
- [Main Process, Windows, and Menu](5.1-Main-Process-Windows-and-Menu)
- [IPC Contracts and Validation](5.2-IPC-Contracts-and-Validation)
- [Security Model](5.3-Security-Model)

---

## Process Topology and Overview

The application architecture separates privileges across the Electron main process, a sandboxed preload boundary, a strict renderer process, and off-thread Web Workers [docs/ARCHITECTURE.md:10-33](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L33). 

```mermaid
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:2px;
    
    subgraph sub_MainProcess["Main Process (Node.js)"]
        Main["electron/main.ts"]
        Sec["electron/security.ts"]
        IPC["electron/ipc.ts"]
    end

    subgraph sub_Preload["Preload Boundary"]
        Preload["electron/preload.ts"]
    end

    subgraph sub_Renderer["Renderer Process"]
        MainUI["src/main.ts"]
    end

    Main -->|CustomProtocol| AppProtocol["app:// protocol handler"]
    IPC -->|ZodValidation| IPCChannels["openFile, saveFile, openExternal, getAppInfo"]
    Preload -->|contextBridge| MainUI
    
    Title["Process Topology and IPC Bridge"]
```
*Sources: [docs/ARCHITECTURE.md:10-33](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L33)*

---

## 5.1 Main Process, Windows, and Menu

The main process initializes the application lifecycle, manages window state persistence, builds the native application menu, and intercepts requests through a custom protocol handler [docs/ARCHITECTURE.md:10-16](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L16). 

[electron/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/main.ts) enforces a single-instance lock to prevent multiple concurrent instances and coordinates window creation using `windowState.ts` to preserve geometry [docs/ARCHITECTURE.md:61](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L61). The packaged application bypasses `file://` loading by registering a custom `app://` protocol handler that resolves paths securely via `appPath.ts` while blocking path traversal attempts [docs/ARCHITECTURE.md:55](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L55).

For implementation details, see [Main Process, Windows, and Menu](5.1-Main-Process-Windows-and-Menu).

*Sources: [docs/ARCHITECTURE.md:10-16](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L10-L16), [docs/ARCHITECTURE.md:55](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L55), [docs/ARCHITECTURE.md:61](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L61)*

---

## 5.2 IPC Contracts and Validation

Communication between the sandboxed renderer and the privileged main process is channeled through exactly four typed IPC endpoints: `openFile`, `saveFile`, `openExternal`, and `getAppInfo` [docs/ARCHITECTURE.md:13-19](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L13-L19). 

The preload script ([electron/preload.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/preload.ts)) exposes these operations to the renderer via `contextBridge`, ensuring no direct Node.js primitives leak into the UI context [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L18-L21). In the main process, [electron/ipc.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/ipc.ts) intercepts requests and validates payloads using shared Zod schemas ([src/shared/schemas.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/schemas.ts)) while enforcing payload size limits defined in [src/shared/types.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts) [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40).

```mermaid
graph TD
    classDef default fill:#fff,stroke:#333,stroke-width:2px;

    Renderer["Renderer window.outbreakscope"] -->|IPC invoke| Preload["electron/preload.ts"]
    Preload -->|ipcRenderer.invoke| IPC["electron/ipc.ts"]
    IPC -->|Parse & Validate| Schemas["src/shared/schemas.ts"]
    Schemas -->|Type Check| Handlers["File / System Handlers"]

    Title["IPC Request Validation Pipeline"]
```
*Sources: [docs/ARCHITECTURE.md:13-21](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L13-L21), [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40), [electron/allowlist.ts:1-27](https://github.com/reeper316099/OutbreakScope/blob/main/electron/allowlist.ts#L1-L27)*

For implementation details, see [IPC Contracts and Validation](5.2-IPC-Contracts-and-Validation).

*Sources: [docs/ARCHITECTURE.md:13-21](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L13-L21), [docs/ARCHITECTURE.md:40](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L40)*

---

## 5.3 Security Model

OutbreakScope implements strict defense-in-depth hardening to eliminate remote code execution and unauthorized data access vectors [docs/ARCHITECTURE.md:51-64](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L51-L64). 

The renderer window initializes with `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, and `webSecurity: true` [docs/ARCHITECTURE.md:53](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L53). Session-level request interceptors in [electron/security.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/security.ts) block all outgoing `http(s)`, `ws(s)`, and `ftp` requests [docs/ARCHITECTURE.md:57](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L57). External navigation and permission prompts are globally denied, while user-initiated link clicks are filtered against `ALLOWED_EXTERNAL_HOSTS` defined in [electron/allowlist.ts](https://github.com/reeper316099/OutbreakScope/blob/main/electron/allowlist.ts) [electron/allowlist.ts:3-13](https://github.com/reeper316099/OutbreakScope/blob/main/electron/allowlist.ts#L3-L13). Content Security Policy (CSP) headers disallow inline scripts and restrict resource loading to `'self'` [docs/ARCHITECTURE.md:56](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L56). End-to-end security compliance is verified via automated suites like [tests/e2e/security.spec.ts](https://github.com/reeper316099/OutbreakScope/blob/main/tests/e2e/security.spec.ts) [docs/ARCHITECTURE.md:64](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L64).

For implementation details, see [Security Model](5.3-Security-Model).

*Sources: [docs/ARCHITECTURE.md:51-64](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L51-L64), [electron/allowlist.ts:3-13](https://github.com/reeper316099/OutbreakScope/blob/main/electron/allowlist.ts#L3-L13)*

---
