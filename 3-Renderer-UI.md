# Renderer UI

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html)
- [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts)

</details>



The renderer layer of OutbreakScope is built entirely on plain DOM manipulation without heavy frontend frameworks, relying on a reactive state store, component-based rendering functions, HTML5 Canvas charting, and Web Worker integrations. The application shell bootstraps in [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts) [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189) and manages view routing, undo/redo history, theme toggling, and global keyboard shortcuts.

The architecture connects core simulation and fitting modules to user interactions via distinct views and charts defined in the UI layout ([src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html)) [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172).

```mermaid
graph TD
    sub_main["src/main.ts"] -->|Bootstraps| app_shell["App Shell & Navigation"]
    app_shell -->|Manages State| store_class["ScenarioStore src/ui/store.ts"]
    store_class -->|Updates| views_sim["Scenario Mode src/ui/simulator.ts"]
    store_class -->|Updates| views_fit["Fit Mode src/ui/fitView.ts"]
    views_sim -->|Renders| charts_main["Charts src/ui/lineChart.ts"]
    views_fit -->|Workers| worker_fit["Fit Workers src/workers/fit.worker.ts"]
```
*Figure 3.1: Renderer Component Topology and State Flow*
Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 3.1 App Shell, State Store, and Theming

The application container structure is defined in [src/index.html](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html) [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172), providing a top navigation bar, status disclaimer, left rail view switcher (`#rail`), and view containers. Bootstrapping occurs in [src/main.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts) [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), which initializes the `ScenarioStore`, view history (`History`), theme system (`initTheme`), and runs security/preload self-checks. State mutations are managed via undo/redo stacks and preview handlers.

For details on the bootstrap sequence, store implementation, undo/redo mechanics, tokens, and the about view, see [App Shell, State Store, and Theming](3.1-App-Shell-State-Store-and-Theming).

Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 3.2 Scenario Mode Views

Scenario mode allows users to interactively configure compartmental epidemiological models, adjust timeline interventions, and execute deterministic or stochastic simulations. The main container is managed by `initSimulator`, which ties together parameters controls, interactive timelines, comparative scenario slots, and results panels.

```mermaid
graph TD
    sim_init["initSimulator src/ui/simulator.ts"] -->|Controls| ctrl_main["controls.ts"]
    sim_init -->|Timeline| time_root["timeline.ts"]
    sim_init -->|Execution| sim_core["runScenario src/sim/scenario.ts"]
    sim_core -->|Results| res_panel["resultsPanel.ts"]
    sim_init -->|Comparison| comp_slots["compare.ts"]
```
*Figure 3.2: Scenario Mode UI Interaction Workflow*
Sources: [src/main.ts:1-40](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L40), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

For details on simulator components, controls, timelines, comparison tools, and the RK4 demo, see [Scenario Mode Views](3.2-Scenario-Mode-Views).

Sources: [src/main.ts:1-40](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L40), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 3.3 Fit Mode Views

The data-fitting workflow enables users to upload observed epidemiological time series datasets, configure observation models, run stage-1 optimization and MCMC chains, and inspect convergence diagnostics. The UI coordinates import dialogs, client dataset selection, optimization status, and diagnostic readouts.

For details on the fit workflow components, diagnostics views, and dataset integration, see [Fit Mode Views](3.3-Fit-Mode-Views).

Sources: [src/main.ts:1-40](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L40), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---

## 3.4 Charts, Data Tables, and Accessibility

Data visualization across compartments, incidence rates, reproduction numbers ($R_{eff}$), and stochastic ensembles relies on custom canvas-rendered charts (`lineChart`, `ensembleChart`). Accessibility is enforced through MathML annotations, tabular data fallbacks (`dataTable`), and keyboard navigation support.

For details on chart rendering, color palettes, math formulas, text-table fallbacks, and accessibility compliance, see [Charts, Data Tables, and Accessibility](3.4-Charts-Data-Tables-and-Accessibility).

Sources: [src/main.ts:1-189](https://github.com/reeper316099/OutbreakScope/blob/main/src/main.ts#L1-L189), [src/index.html:1-172](https://github.com/reeper316099/OutbreakScope/blob/main/src/index.html#L1-L172)

---
