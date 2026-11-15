# Testing and Numerical Verification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [tests/e2e/helpers.ts](https://github.com/reeper316099/OutbreakScope/blob/main/tests/e2e/helpers.ts)
- [tsconfig.test.json](https://github.com/reeper316099/OutbreakScope/blob/main/tsconfig.test.json)

</details>



## Purpose and Scope
This page provides an overview of the testing and numerical verification strategy for OutbreakScope, covering unit testing suites, end-to-end (e2e) tests, performance budgeting, and SciPy-based cross-checks. 

OutbreakScope maintains rigorous verification standards to ensure numerical stability, mathematical accuracy, UI responsiveness, and security posture across desktop environments.

For details, see the child pages:
- [Unit Tests](7.1-Unit-Tests)
- [End-to-End Tests](7.2-End-to-End-Tests)
- [Performance Budgets](7.3-Performance-Budgets)
- [Reference Fixtures and Cross-Checks](7.4-Reference-Fixtures-and-Cross-Checks)

---

## Testing Architecture Overview

```mermaid
graph TD
    A["Testing Strategy"] --> B["Unit Tests"]
    A --> C["End-to-End Tests"]
    A --> D["Performance Budgets"]
    A --> E["Numerical Cross-Checks"]

    B --> B1["tests/sim/**/*.test.ts"]
    B --> B2["tests/io/**/*.test.ts"]
    
    C --> C1["tests/e2e/helpers.ts"]
    C --> C2["Playwright Electron Suite"]

    D --> D1["tests/perf.spec.ts"]
    
    E --> E1["tools/crosscheck.py"]
    E --> E2["tests/fixtures/reference"]

    subCodeSim["Code Entities: tsconfig.test.json"]
    style subCodeSim fill:none,stroke:none
```
*Sources: [tsconfig.test.json:1-14](https://github.com/reeper316099/OutbreakScope/blob/main/tsconfig.test.json#L1-L14), [tests/e2e/helpers.ts:1-65](https://github.com/reeper316099/OutbreakScope/blob/main/tests/e2e/helpers.ts#L1-L65)*

---

## 7.1 Unit Tests
Unit tests validate isolated modules in the simulation core ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim)), data parsers ([src/io](https://github.com/reeper316099/OutbreakScope/blob/main/src/io)), likelihood functions, optimization pipelines, and policy/design constraints. Powered by Vitest and configured using [tsconfig.test.json](https://github.com/reeper316099/OutbreakScope/blob/main/tsconfig.test.json), these tests execute fast without requiring a browser or Electron shell.

For details, see [Unit Tests](7.1-Unit-Tests).

---

## 7.2 End-to-End Tests
End-to-end tests exercise the packaged or built application via Playwright for Electron. The test harness uses helper modules like [tests/e2e/helpers.ts](https://github.com/reeper316099/OutbreakScope/blob/main/tests/e2e/helpers.ts) to manage temporary profiles, launch the application window (`launchApp`), stub native dialogs (`stubDialogs`), and emulate menu triggers (`menu`).

```mermaid
graph TD
    H[tests/e2e/helpers.ts] -->|launchApp| EA["ElectronApplication"]
    EA -->|firstWindow| P["Page"]
    P -->|stubDialogs| ND["Native Dialog Stubs"]
    P -->|menu| MW["Menu Dispatch Event"]
    P -->|ready| CW["#check-worker Assertion"]

    subCodeE2E["Code Entities: tests/e2e/helpers.ts"]
    style subCodeE2E fill:none,stroke:none
```
*Sources: [tests/e2e/helpers.ts:1-65](https://github.com/reeper316099/OutbreakScope/blob/main/tests/e2e/helpers.ts#L1-L65)*

For details, see [End-to-End Tests](7.2-End-to-End-Tests).

---

## 7.3 Performance Budgets
Performance tracking ensures that heavy mathematical operations, Monte Carlo ensembles, and UI interactions remain within strict operational thresholds. Performance specifications monitor long tasks, slider responsiveness, and fitting execution times.

For details, see [Performance Budgets](7.3-Performance-Budgets).

---

## 7.4 Reference Fixtures and Cross-Checks
To verify the fidelity of the TypeScript simulation core ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim)), OutbreakScope uses Python-based reference scripts ([tools/crosscheck.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/crosscheck.py), [tools/gen_reference.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/gen_reference.py), [tools/gen_rng_kat.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/gen_rng_kat.py)) alongside SciPy to run numerical cross-checks against known mathematical benchmarks and golden fixtures.

For details, see [Reference Fixtures and Cross-Checks](7.4-Reference-Fixtures-and-Cross-Checks).

---
