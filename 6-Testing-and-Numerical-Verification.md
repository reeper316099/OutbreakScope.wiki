# Testing and Numerical Verification

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [go/e2e/app_test.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/e2e/app_test.go)
- [tests/unit/policy.test.ts](https://github.com/reeper316099/OutbreakScope/blob/main/tests/unit/policy.test.ts)

</details>



## Purpose and Scope
This page provides an overview of the testing and numerical verification strategy for OutbreakScope, covering Go unit test suites, TypeScript Vitest suites (including policy constraints), Go-based end-to-end (e2e) application drivers, and Python/SciPy-based numerical cross-checks. 

OutbreakScope maintains rigorous verification standards to ensure numerical stability, mathematical accuracy, UI responsiveness, and security posture across desktop environments.

For details, see the child pages:
- [Unit Tests (Go and TypeScript)](6.1-Unit-Tests-Go-and-TypeScript)
- [End-to-End Tests](6.2-End-to-End-Tests)
- [Reference Fixtures and Cross-Checks](6.3-Reference-Fixtures-and-Cross-Checks)

---

## Testing Architecture Overview

```mermaid
graph TD
    A["TestingStrategy"] --> B["GoUnitTests"]
    A --> C["VitestSuites"]
    A --> D["GoE2ETests"]
    A --> E["PythonCrossChecks"]

    B --> B1["internal/sim"]
    B --> B2["internal/dataio"]
    C --> C1["tests/unit/policy.test.ts"]
    D --> D1["go/e2e/app_test.go"]
    E --> E1["tools/crosscheck.py"]

    subCodeTesting["Code Entities: go/e2e/app_test.go, tests/unit/policy.test.ts"]
    style subCodeTesting fill:none,stroke:none
```
*Sources: [go/e2e/app_test.go:1-99](https://github.com/reeper316099/OutbreakScope/blob/main/go/e2e/app_test.go#L1-L99), [tests/unit/policy.test.ts:1-47](https://github.com/reeper316099/OutbreakScope/blob/main/tests/unit/policy.test.ts#L1-L47)*

---

## 6.1 Unit Tests (Go and TypeScript)
Unit tests validate isolated modules in both the Go backend (`internal/sim`, `internal/dataio`, `internal/shell`) and the TypeScript frontend ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim), [src/io](https://github.com/reeper316099/OutbreakScope/blob/main/src/io)). TypeScript suites powered by Vitest also enforce strict design constraints and policy checks, such as verifying the complete absence of banned network APIs or random number generators (`Math.random`) in shipped code [tests/unit/policy.test.ts:23-39](https://github.com/reeper316099/OutbreakScope/blob/main/tests/unit/policy.test.ts#L23-L39).

For details, see [Unit Tests (Go and TypeScript)](6.1-Unit-Tests-Go-and-TypeScript).

---

## 6.2 End-to-End Tests
End-to-end tests exercise the packaged or built application via [go/e2e/app_test.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/e2e/app_test.go). The test runner launches a test-hook-enabled binary with a hidden window and a scripted JavaScript driver (`driver.js`), piping stdout to validate ensemble runs, cancellations, file operations, fitting workflows, and security restrictions.

```mermaid
graph TD
    A["go/e2e/app_test.go"] -->|"exec.Command(bin)"| B["OutbreakScopeApp"]
    B -->|"OUTBREAKSCOPE_TEST_SCRIPT=driver.js"| C["driver.js"]
    C -->|"StdoutPipe"| D["bufio.Scanner"]
    D -->|"LOG E2E JSON"| E["e2eStepValidation"]

    subCodeE2EDriver["Code Entities: go/e2e/app_test.go"]
    style subCodeE2EDriver fill:none,stroke:none
```
*Sources: [go/e2e/app_test.go:25-98](https://github.com/reeper316099/OutbreakScope/blob/main/go/e2e/app_test.go#L25-L98)*

For details, see [End-to-End Tests](6.2-End-to-End-Tests).

---

## 6.3 Reference Fixtures and Cross-Checks
To verify the fidelity of the numerical cores, OutbreakScope uses Python-based reference generation and cross-check scripts ([tools/gen_reference.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/gen_reference.py), [tools/gen_rng_kat.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/gen_rng_kat.py), [tools/crosscheck.py](https://github.com/reeper316099/OutbreakScope/blob/main/tools/crosscheck.py)) alongside SciPy. These tools ensure bit-for-bit and curve parity against golden fixture files stored under [tests/fixtures/reference](https://github.com/reeper316099/OutbreakScope/blob/main/tests/fixtures/reference).

For details, see [Reference Fixtures and Cross-Checks](6.3-Reference-Fixtures-and-Cross-Checks).

---
