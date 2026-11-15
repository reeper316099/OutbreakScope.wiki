# Data Import, Export, and Datasets

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [datasets/manifest.json](https://github.com/reeper316099/OutbreakScope/blob/main/datasets/manifest.json)
- [src/io/csv.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/csv.ts)

</details>



This section covers the data infrastructure of OutbreakScope, located in [src/io](https://github.com/reeper316099/OutbreakScope/blob/main/src/io) and the bundled dataset directory. OutbreakScope provides robust ingestion mechanisms for external case-count data, state serialization via session files, figure and table exports, and a collection of curated real-world and synthetic epidemiological datasets.

For detailed technical documentation on parsing algorithms, validation rules, export functions, and dataset metadata, see the respective child pages:
- [CSV Parsing and Session Files](6.1-CSV-Parsing-and-Session-Files)
- [Bundled Datasets and Provenance](6.2-Bundled-Datasets-and-Provenance)

---

## Data Ingestion and Export Architecture

The data subsystem bridges user files with the simulation and fitting engine ([src/sim](https://github.com/reeper316099/OutbreakScope/blob/main/src/sim)). The import workflow handles automatic delimiter detection, robust header mapping, and defensive parsing to ensure that malformed CSVs yield actionable diagnostic messages rather than silent failures.

```mermaid
graph TD
    RawCSVText["RawCSVText"] -->|"parseCsvText()"| B["ParsedCsv src/io/csv.ts"]
    B -->|"suggestMapping()"| C["ColumnMapping src/io/csv.ts"]
    C -->|"ObservedSeries"| D["FitClient src/sim/"]
    D -->|"SimulationResults"| E["exportCsv / exportPng src/io/export.ts"]
```
*Sources: [src/io/csv.ts:91-165](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/csv.ts#L91-L165)*

---

## 6.1 CSV Parsing and Session Files

OutbreakScope enforces strict validation when importing external time-series data or loading saved project states. The CSV parser ([src/io/csv.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/csv.ts)) detects delimiters (commas, tabs, semicolons, pipes), handles quoted fields with embedded newlines, and constructs descriptive error or warning objects for anomalous rows. Session files ([src/io/session.ts](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/session.ts)) serialize complete scenario configurations and fit parameters using validated schemas.

For complete details on tolerant parsing algorithms, schema validation, and export routines, see [CSV Parsing and Session Files](6.1-CSV-Parsing-and-Session-Files).

*Sources: [src/io/csv.ts:1-190](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/csv.ts#L1-L190)*

---

## 6.2 Bundled Datasets and Provenance

OutbreakScope includes pre-packaged epidemiological datasets to allow immediate exploration of curve fitting and inference without requiring external file downloads. These datasets are cataloged in [datasets/manifest.json](https://github.com/reeper316099/OutbreakScope/blob/main/datasets/manifest.json) and include historical weekly influenza hospitalizations from Utah (sourced from the CDC National Healthcare Safety Network) as well as synthetic SEIR test series [datasets/manifest.json:1-107](https://github.com/reeper316099/OutbreakScope/blob/main/datasets/manifest.json#L1-L107).

```mermaid
graph TD
    ManifestMetadata["ManifestMetadata"] -->|"datasets/manifest.json"| B["datasets.ts Loader"]
    B -->|"RealData"| C["ut-flu-hosp-2024-25.csv"]
    B -->|"SyntheticData"| D["synthetic-seir-weekly.csv"]
    C --> E["FitPipeline src/sim/"]
    D --> E
```
*Sources: [datasets/manifest.json:1-107](https://github.com/reeper316099/OutbreakScope/blob/main/datasets/manifest.json#L1-L107), [src/io/csv.ts:1-10](https://github.com/reeper316099/OutbreakScope/blob/main/src/io/csv.ts#L1-L10)*

For licensing notes, attribution guidelines, and detailed dataset caveats, see [Bundled Datasets and Provenance](6.2-Bundled-Datasets-and-Provenance).

---
