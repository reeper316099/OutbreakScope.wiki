# Data Import, Export, and Datasets

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [bench/results/rounds-app/go-hidden.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds-app/go-hidden.json)
- [bench/results/rounds-app/js-1.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds-app/js-1.json)
- [bench/results/rounds-app/js-2.json](https://github.com/reeper316099/OutbreakScope/blob/main/bench/results/rounds-app/js-2.json)
- [docs/go-port/phase-4-io.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md)
- [docs/go-port/phase-5-shell.md](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-5-shell.md)
- [go/internal/dataio/csv.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go)

</details>



OutbreakScope maintains a dual data I/O architecture across the Go backend ([go/internal/dataio](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio)) and legacy frontend layers ([src/io](https://github.com/reeper316099/OutbreakScope/blob/main/src/io)). This subsystem handles robust, defensive time-series CSV ingestion, scenario session serialization, standardized metric and figure exports, and bundled epidemiological datasets embedded directly into the application binary.

For detailed technical documentation on parsing algorithms, validation rules, export functions, and dataset metadata, see the respective child pages:
- [CSV Parsing, Sessions, and Export](5.1-CSV-Parsing-Sessions-and-Export)
- [Bundled Datasets and Provenance](5.2-Bundled-Datasets-and-Provenance)

---

## Dual Data I/O Architecture

The data subsystem bridges user files with simulation and fitting engines across both the Go core and the TypeScript web-view shell. The import workflow handles automatic byte-order mark stripping, delimiter detection ([go/internal/dataio/csv.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go)), robust header mapping, and defensive parsing to ensure that malformed CSVs yield actionable diagnostic messages rather than silent failures [docs/go-port/phase-4-io.md:7-13](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md#L7-L13).

```mermaid
graph TD
    subgraph "Go Backend and Dataio Layer"
        RawFile["Raw CSV / JSON File"] -->|"dataio.ParseCsvText"| Parsed["go/internal/dataio/csv.go"]
        Parsed -->|"dataio.ImportProblem"| Reporter["Validation Engine"]
        Reporter -->|"go/internal/dataio"| Engine["Simulation Core go/internal/sim"]
    end
    subgraph "Frontend Layer"
        WebInput["Browser File API"] -->|"src/io/csv.ts"| TSParser["TypeScript Parser"]
    end
```
*Sources: [docs/go-port/phase-4-io.md:7-13](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md#L7-L13), [go/internal/dataio/csv.go:1-65](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go#L1-L65)*

---

## 5.1 CSV Parsing, Sessions, and Export

OutbreakScope enforces strict structural and semantic validation when importing external time-series data or loading saved project states. The parser implemented in [go/internal/dataio/csv.go](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go) detects delimiters (commas, tabs, semicolons, pipes), handles quoted fields with embedded newlines, and constructs descriptive `ImportProblem` objects containing line-number references [go/internal/dataio/csv.go:15-65](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go#L15-L65). Session files serialize complete scenario configurations and fit parameters using validated schemas.

For complete details on tolerant parsing algorithms, schema validation, and export routines, see [CSV Parsing, Sessions, and Export](5.1-CSV-Parsing-Sessions-and-Export).

*Sources: [docs/go-port/phase-4-io.md:7-13](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md#L7-L13), [go/internal/dataio/csv.go:15-65](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/csv.go#L15-L65)*

---

## 5.2 Bundled Datasets and Provenance

OutbreakScope includes pre-packaged epidemiological datasets to allow immediate exploration of curve fitting and inference without requiring external file downloads. These datasets are cataloged in [datasets/manifest.json](https://github.com/reeper316099/OutbreakScope/blob/main/datasets/manifest.json) and are mirrored into [go/internal/dataio/bundled](https://github.com/reeper316099/OutbreakScope/blob/main/go/internal/dataio/bundled), where they are compiled directly into the application binary using `go:embed` [docs/go-port/phase-4-io.md:12](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md#L12).

```mermaid
graph TD
    subgraph "Dataset Storage and Manifest"
        Manifest["datasets/manifest.json"] -->|"Metadata Validation"| GoEmbed["go/internal/dataio/bundled"]
        GoEmbed -->|"go:embed"| CompiledBin["Compiled Executable Binary"]
    end
    subgraph "Runtime Consumption"
        CompiledBin -->|"Dataset Loader"| FitPipeline["Fit Pipeline go/internal/sim"]
    end
```
*Sources: [docs/go-port/phase-4-io.md:12](https://github.com/reeper316099/OutbreakScope/blob/main/docs/go-port/phase-4-io.md#L12)*

For licensing notes, attribution guidelines, and detailed dataset caveats, see [Bundled Datasets and Provenance](5.2-Bundled-Datasets-and-Provenance).

---
