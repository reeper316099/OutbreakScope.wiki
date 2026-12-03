# Frontend (src/)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/screenshots/simulator-light.png](https://github.com/reeper316099/OutbreakScope/blob/main/docs/screenshots/simulator-light.png)
- [docs/screenshots/stochastic-dark.png](https://github.com/reeper316099/OutbreakScope/blob/main/docs/screenshots/stochastic-dark.png)
- [src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html)
- [src/io/export.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/export.ts)
- [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts)
- [src/shared/schemas.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/schemas.ts)
- [src/shared/types.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/shared/types.ts)
- [src/ui/cards.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/cards.ts)
- [src/ui/datasetFiles.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/datasetFiles.ts)
- [src/ui/fitClient.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts)

</details>



The frontend of OutbreakScope provides a plain-DOM TypeScript renderer served inside the Wails web view. It avoids heavy frontend frameworks, relying instead on a reactive state store, component-based rendering functions, HTML5 Canvas charting, and Go-backed asynchronous compute bridges ([src/ui/goCompute.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/goCompute.ts)) [src/ui/fitClient.ts:1-10](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts#L1-L10). The application shell bootstraps in [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts) [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189) and manages view routing, undo/redo history, theme toggling, and global keyboard shortcuts.

The architecture connects core simulation and fitting modules to user interactions via distinct views and charts defined in the UI layout ([src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html)) [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172).

```mermaid
graph TD
    sub_main["src/main.ts"] -->|Bootstraps| app_shell["App Shell & Navigation"]
    app_shell -->|Manages State| store_class["ScenarioStore src/ui/store.ts"]
    store_class -->|Updates| views_sim["Scenario Mode src/ui/simulator.ts"]
    store_class -->|Updates| views_fit["Fit Mode src/ui/fitView.ts"]
    views_sim -->|Renders| charts_main["Charts src/ui/lineChart.ts"]
    views_fit -->|Invokes Job| client_fit["Fit Client src/ui/fitClient.ts"]
```
*Figure 4.1: Renderer Component Topology and State Flow*
Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172), [src/ui/fitClient.ts:1-30](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts#L1-L30)

---

```mermaid
graph TD
    sim["simulator.ts"] -->|Executes Runs| scengen["runScenario src/sim/scenario.ts"]
    fit["fitView.ts"] -->|Invokes Fit Job| fitclient["startFit src/ui/fitClient.ts"]
    fitclient -->|Calls Bridge| gocompute["compute src/ui/goCompute.ts"]
    gocompute -->|Wails Bindings| backend["Go Backend Compute Bridge"]
```
*Figure 4.2: Client-to-Backend Execution Flow*
Sources: [src/main.ts:38-39](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L38-L39), [src/ui/fitClient.ts:25-79](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts#L25-L79)

---

## 4.1 App Shell, State Store, and Theming

The application container structure is defined in [src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html) [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172), providing a top navigation bar, status disclaimer, left rail view switcher (`#rail`), and view containers. Bootstrapping occurs in [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts) [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), which initializes the `ScenarioStore`, view history (`History`), theme system (`initTheme`), and runs security/preload self-checks. State mutations are managed via undo/redo stacks and preview handlers.

For details on the bootstrap sequence, store implementation, undo/redo mechanics, tokens, and the about view, see [App Shell, State Store, and Theming](4.1-App-Shell-State-Store-and-Theming).

Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 4.2 Scenario Mode Views

Scenario mode allows users to interactively configure compartmental epidemiological models, adjust timeline interventions, and execute deterministic or stochastic simulations. The main container is managed by `initSimulator`, which ties together parameters controls, interactive timelines, comparative scenario slots, and results panels.

For details on simulator components, controls, timelines, comparison tools, and the RK4 demo, see [Scenario Mode Views](4.2-Scenario-Mode-Views).

Sources: [src/main.ts:1-40](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L40), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 4.3 Fit Mode Views

The data-fitting workflow enables users to upload observed epidemiological time series datasets, configure observation models, run stage-1 optimization and MCMC chains via Go compute bindings ([src/ui/fitClient.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts)) [src/ui/fitClient.ts:25-79](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts#L25-L79), and inspect convergence diagnostics. The UI coordinates import dialogs, client dataset selection, optimization status, and diagnostic readouts.

For details on the fit workflow components, diagnostics views, and dataset integration, see [Fit Mode Views](4.3-Fit-Mode-Views).

Sources: [src/main.ts:1-40](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L40), [src/ui/fitClient.ts:25-79](https://github.com/reeper316099/OutbreakScope/blob/main/src/ui/fitClient.ts#L25-L79)

---

## 4.4 Charts, Data Tables, and Accessibility

Data visualization across compartments, incidence rates, reproduction numbers ($R_{eff}$), and stochastic ensembles relies on custom canvas-rendered charts (`lineChart`, `ensembleChart`). Accessibility is enforced through MathML annotations, tabular data fallbacks (`dataTable`), and keyboard navigation support.

For details on chart rendering, color palettes, math formulas, text-table fallbacks, and accessibility compliance, see [Charts, Data Tables, and Accessibility](4.4-Charts-Data-Tables-and-Accessibility).

Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---
