# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [MODEL.md](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md)
- [README.md](https://github.com/reeper316099/OutbreakScope/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md)
- [eslint.config.js](https://github.com/reeper316099/OutbreakScope/blob/main/eslint.config.js)
- [vitest.config.ts](https://github.com/reeper316099/OutbreakScope/blob/main/vitest.config.ts)

</details>



## Purpose and Scope

This page provides formal technical definitions for key epidemiological concepts, mathematical numerical methods, statistical diagnostic metrics, and codebase-specific architecture terms used throughout OutbreakScope. Each term includes its formal definition, how it maps to the application's implementation, and direct code pointers.

---

## 1. Epidemiological and Mathematical Terms

### SIR Model
A compartmental epidemiological model dividing a population into **Susceptible ($S$)**, **Infectious ($I$)**, and **Recovered ($R$)** compartments. 
- **Implementation:** Defined as a system of ordinary differential equations (ODEs) where transmission depends on the contact rate and recovery rate $\gamma = 1 / T_{\text{inf}}$.
- **Code pointers:** Model structures and right-hand side (RHS) generators are implemented in [docs/ARCHITECTURE.md:71-78](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L71-L78) and described in [MODEL.md:28-31](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L28-L31).

### SEIR Model
An extension of the SIR model that includes an **Exposed ($E$)** compartment for individuals who have been infected but are not yet infectious.
- **Implementation:** Introduces an incubation period $T_{\text{inc}}$ with progression rate $\sigma = 1 / T_{\text{inc}}$. 
- **Code pointers:** ODE definitions and rate equations are located in [MODEL.md:33-37](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L33-L37).

### Leaky Vaccine
A vaccination model where vaccinated individuals ($V$) remain susceptible to infection, but their effective susceptibility and force of infection are reduced by a leaky efficacy factor $(1 - e)$.
- **Implementation:** OutbreakScope models SEIR + V without waning, assuming immediate protection for individuals entering the $V$ compartment from $S$.
- **Code pointers:** Equations and state transitions are specified in [MODEL.md:39-47](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L39-L47).

### Basic Reproduction Number ($R_0$)
The expected number of secondary infections produced by a single infectious individual in a completely susceptible population with no interventions.
- **Implementation:** Converted via user parameters into internal transmission rate $\beta = R_0 \cdot \gamma$.
- **Code pointers:** Parameter conversion logic resides in [MODEL.md:12-16](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L12-L16) and [docs/ARCHITECTURE.md:71-78](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L71-L78).

### Effective Reproduction Number ($R_{\text{eff}}$)
The average number of secondary cases generated per infectious individual at time $t$ given population immunity levels and active interventions.
- **Implementation:** Calculated dynamically from the active state vector, contact multiplier $c(t)$, and vaccine efficacy.
- **Code pointers:** Mathematical formulation is detailed in [MODEL.md:52-52](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L52).

### Fizzle
An epidemiological phenomenon where a stochastic simulation run dies out early due to demographic stochasticity before triggering a major outbreak.
- **Implementation:** Realizations where cumulative infections fail to exceed a specific threshold (e.g., 5% of $N$) are classified as fizzles and tallied alongside theoretical extinction probabilities.
- **Code pointers:** Threshold definitions and theoretical comparisons are outlined in [README.md:56-56](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L56) and [MODEL.md:64-65](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L64-L65).

### Observation Model
The statistical mapping that translates true epidemiological infection onsets into reported case counts.
- **Implementation:** Accounts for reporting fractions and optional reporting delays using Poisson or Negative-Binomial likelihood distributions.
- **Code pointers:** Likelihood definitions are structured around fittings described in [README.md:36-37](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L36-L37).

Sources: [docs/ARCHITECTURE.md:71-78](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L71-L78), [MODEL.md:1-69](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L1-L69), [README.md:36-56](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L36-L56)

---

## 2. Numerical and Simulation Methods

### Runge-Kutta 4th Order (RK4)
A classical deterministic iterative numerical method used to solve systems of ODEs with fourth-order accuracy.
- **Implementation:** Advances the state vector $y_n$ by step size $h$ using weighted averages of four increments ($k_1, k_2, k_3, k_4$), enforcing exact stops at intervention boundaries.
- **Code pointers:** Mathematical specification is detailed in [MODEL.md:67-68](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L67-L68).

### Gillespie Algorithm
An exact stochastic simulation algorithm (SSA) used to simulate discrete event-driven trajectories of chemical or epidemiological reactions.
- **Implementation:** Used in stochastic ensemble sharding to sample exact times and types of infection, progression, recovery, and vaccination events.
- **Code pointers:** Stochastic execution modes are governed through worker sharding described in [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32).

### Chain-Binomial Model
A discrete-time stochastic model where transitions between compartments over fixed time steps (days) follow binomial distributions.
- **Implementation:** Provides an alternative discrete stochastic simulation framework alongside the continuous-time Gillespie algorithm.
- **Code pointers:** Comparative validation against theoretical limits is noted in [README.md:56-57](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L56-L57).

### xoshiro128**
A fast, 32-bit pseudorandom number generator (PRNG) with strong statistical properties.
- **Implementation:** Used across all stochastic simulation modules to guarantee identical, deterministic, and reproducible realizations given a fixed seed. Strict lint rules forbid the use of native `Math.random()`.
- **Code pointers:** RNG constraints and ESLint rules are enforced via [eslint.config.js:43-51](https://github.com/reeper316099/OutbreakScope/blob/main/eslint.config.js#L43-L51) and validated in [README.md:58-58](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L58).

```mermaid
graph TD
    A["Math.random"] -->|Forbidden| B["ESLint Rule: no-restricted-properties"]
    C["src/sim/rng.ts"] -->|xoshiro128** Seeded PRNG| D["Stochastic Simulators"]
    D --> E["Gillespie SSA"]
    D --> F["Chain-Binomial"]
    
    subD["Code Entity Space"]
    style subD fill:none,stroke:none
```
*Diagram 1: Transition from prohibited global randomness to the codebase-enforced PRNG implementation.*

Sources: [eslint.config.js:43-51](https://github.com/reeper316099/OutbreakScope/blob/main/eslint.config.js#L43-L51), [MODEL.md:67-68](https://github.com/reeper316099/OutbreakScope/blob/main/MODEL.md#L67-L68), [README.md:56-58](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L56-L58), [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32)

---

## 3. Optimization, MCMC, and Statistical Diagnostics

### Nelder-Mead Optimization
A derivative-free numerical optimization method used to find the minimum of an objective function in a multidimensional space.
- **Implementation:** Serves as the stage-1 optimization pass in the fitting pipeline to locate maximum likelihood estimates prior to sampling.
- **Code pointers:** Pipeline execution stages are referenced in [README.md:39-39](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L39) and architecture worker definitions in [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32).

### Adaptive Metropolis MCMC
A Markov Chain Monte Carlo sampling algorithm that adapts its proposal distribution based on the covariance of the visited states.
- **Implementation:** Executes across four parallel worker chains to sample the joint posterior distribution of fitted parameters.
- **Code pointers:** Worker infrastructure is outlined in [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32) and convergence requirements in [README.md:39-40](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L39-L40).

### Gelman-Rubin Statistic ($\hat{R}$)
A convergence diagnostic that compares the variance between multiple chains to the variance within the chains.
- **Implementation:** Used to evaluate whether MCMC chains have mixed adequately; values significantly above 1.0 indicate lack of convergence, triggering warnings in the UI.
- **Code pointers:** Diagnostic requirements and validation checks are listed in [README.md:40-41](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L40-L41).

### Effective Sample Size (ESS)
An estimate of the number of independent samples generated by an MCMC sampler, accounting for autocorrelation among sequential draws.
- **Implementation:** Computed alongside $\hat{R}$ to assess posterior distribution reliability before unlocking fitted numerical summaries.
- **Code pointers:** Diagnostics integration is noted in [README.md:40-41](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L40-L41).

Sources: [README.md:39-41](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L39-L41), [docs/ARCHITECTURE.md:29-32](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L29-L32)

---

## 4. Architecture and Application Modes

### Scenario Mode
The interactive forward-simulation mode of OutbreakScope.
- **Implementation:** Allows users to configure models, timelines, and interventions, executing deterministic runs and background stochastic ensembles to inspect epidemic curves and derived metrics.
- **Code pointers:** Detailed milestone requirements and UI components are outlined in [README.md:23-33](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L23-L33).

### Fit Mode
The data-fitting and parameter-estimation mode of OutbreakScope.
- **Implementation:** Imports observational time-series data, configures observation likelihoods, runs optimizers and MCMC samplers, and displays posterior distributions and predictive bands.
- **Code pointers:** Workflow features and constraints are described in [README.md:35-43](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L35-L43).

### Preload API
The secure boundary script that bridges the isolated renderer process and the privileged Node.js main process.
- **Implementation:** Uses Electron's `contextBridge` to expose a strictly typed, narrow API surface (`OutbreakScopeApi`) consisting of exactly four safe functions.
- **Code pointers:** API definitions and security boundaries are documented in [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L18-L21) and [docs/ARCHITECTURE.md:58-58](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L58).

### `app://` Protocol
A custom registered protocol used to serve application assets securely in packaged production builds.
- **Implementation:** Replaces standard `file://` access, resolving paths strictly through sandboxed directory helpers while attaching rigid Content-Security-Policy (CSP) and `nosniff` headers.
- **Code pointers:** Protocol handler configurations are detailed in [docs/ARCHITECTURE.md:55-55](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L55).

```mermaid
graph TD
    A["electron/main.ts"] -->|Registers protocol| B["app:// Protocol Handler"]
    B -->|Resolves safely via| C["electron/appPath.ts"]
    C -->|Serves build assets with CSP| D["Sandboxed Renderer Window"]
    E["electron/ipc.ts"] -->|Zod Validated IPC| F["electron/preload.ts"]
    F -->|contextBridge window.outbreakscope| D
    
    subE["Code Entity Space"]
    style subE fill:none,stroke:none
```
*Diagram 2: Code entity topology mapping the main process protocol handling and secure IPC preload boundary.*

Sources: [docs/ARCHITECTURE.md:18-21](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L18-L21), [docs/ARCHITECTURE.md:55-58](https://github.com/reeper316099/OutbreakScope/blob/main/docs/ARCHITECTURE.md#L55-L58), [README.md:23-43](https://github.com/reeper316099/OutbreakScope/blob/main/README.md#L23-L43)
