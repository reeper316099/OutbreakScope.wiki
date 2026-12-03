# Build, Packaging, and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitattributes](https://github.com/reeper316099/OutbreakScope/blob/main/.gitattributes)
- [.github/workflows/ci.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml)
- [.github/workflows/go-release.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go-release.yml)
- [.github/workflows/go.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go.yml)
- [CHANGELOG.md](https://github.com/reeper316099/OutbreakScope/blob/main/CHANGELOG.md)
- [RELEASING.md](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md)
- [go/README.md](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md)
- [package.json](https://github.com/reeper316099/OutbreakScope/blob/main/package.json)

</details>



## Purpose and Scope

This page provides a high-level overview of the build tooling, application packaging configurations, release automation workflows, and documentation asset management for OutbreakScope. Following the migration from Electron, OutbreakScope is built as a Go desktop application using the [Wails](https://wails.io) framework, combining a high-performance Go backend with a TypeScript web-view frontend [go/README.md:1-3](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md#L1-L3). Automated CI/CD pipelines on GitHub Actions handle validation, testing, cross-platform packaging, and release publication.

For detailed technical breakdowns, see the respective child pages:
- [Frontend Build and Vendoring](8.1-Frontend-Build-and-Vendoring) — go/cmd/buildfrontend esbuild pipeline, dist embedding, vendored chart.js/zod bundles and license files, wails.json config.
- [Packaging, Icons, and Platform Targets](8.2-Packaging-Icons-and-Platform-Targets) — wails build targets (darwin/universal, windows/amd64, linux/amd64 with webkit2_41), Info.plist, app icons, artifact formats and checksums.
- [CI and Release Automation](8.3-CI-and-Release-Automation) — GitHub Actions go.yml (gofmt, vet, race tests, e2e) and ci.yml (UI checks), go-release.yml packaging workflow, RELEASING.md tagging/verification steps, changelog conventions.
- [Documentation Assets](8.4-Documentation-Assets) — docs/screenshots, demo.gif, social-preview.png and how they are referenced and refreshed.

---

## 8.1 Frontend Build and Vendoring

The frontend interface is constructed from the TypeScript sources in `src/` and bundled for embedding into the Go binary. The build process is orchestrated via [go/cmd/buildfrontend](https://github.com/reeper316099/OutbreakScope/blob/main/go/cmd/buildfrontend) which prepares the assets, manages vendored dependencies (such as Chart.js and Zod), and outputs them to the directory expected by the Wails configuration (`wails.json`) [go/README.md:7-11](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md#L7-L11).

```mermaid
graph TD
    sub0["Natural Language Space"] --> Code0["Code Entity Space"]
    sub0 --> sub1["Frontend Builder Tool"]
    sub0 --> sub2["Wails Application Config"]
    sub0 --> sub3["Vendored Dependencies"]

    sub1 --> Code1["go/cmd/buildfrontend"]
    sub2 --> Code2["wails.json"]
    sub3 --> Code3["package.json"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [go/README.md:7-11](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md#L7-L11), [package.json:20-30](https://github.com/reeper316099/OutbreakScope/blob/main/package.json#L20-L30)*

For details, see [Frontend Build and Vendoring](8.1-Frontend-Build-and-Vendoring).

---

## 8.2 Packaging, Icons, and Platform Targets

Application packaging is driven by the Wails CLI (`wails build`), targeting multiple platforms with specific build tags and system webview requirements [.github/workflows/go-release.yml:16-29](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go-release.yml#L16-L29). Supported targets include universal macOS binaries (`darwin/universal`), Windows x64 executables (`windows/amd64`), and Linux packages (`linux/amd64`) utilizing WebKit2GTK [go/README.md:23-25](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md#L23-L25). Platform icons and metadata (such as `Info.plist`) are bundled into the final distributable artifacts and checksum files.

```mermaid
graph TD
    sub0["Natural Language Space"] --> Code0["Code Entity Space"]
    sub0 --> sub1["Release Packaging Workflow"]
    sub0 --> sub2["Linux WebKit Target"]

    sub1 --> Code1[".github/workflows/go-release.yml"]
    sub2 --> Code2["go/README.md:libwebkit2gtk-4.1-dev"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [.github/workflows/go-release.yml:16-29](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go-release.yml#L16-L29), [go/README.md:23-25](https://github.com/reeper316099/OutbreakScope/blob/main/go/README.md#L23-L25)*

For details, see [Packaging, Icons, and Platform Targets](8.2-Packaging-Icons-and-Platform-Targets).

---

## 8.3 CI and Release Automation

Continuous integration pipelines enforce code quality, formatting, race condition checks, and end-to-end functionality prior to merging or releasing [.github/workflows/go.yml:45-69](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go.yml#L45-L69). The UI components are independently verified via [.github/workflows/ci.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml) [.github/workflows/ci.yml:1-24](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml#L1-L24), while release binaries and checksum manifests are generated via [.github/workflows/go-release.yml](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go-release.yml) [.github/workflows/go-release.yml:1-97](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go-release.yml#L1-L97) upon pushing a version tag in accordance with [RELEASING.md](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md) [RELEASING.md:1-14](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md#L1-L14).

```mermaid
graph TD
    sub0["Natural Language Space"] --> Code0["Code Entity Space"]
    sub0 --> sub1["Go App Pipeline"]
    sub0 --> sub2["UI Checks Pipeline"]
    sub0 --> sub3["Release Guidelines"]

    sub1 --> Code1[".github/workflows/go.yml"]
    sub2 --> Code2[".github/workflows/ci.yml"]
    sub3 --> Code3["RELEASING.md"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [.github/workflows/go.yml:1-69](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/go.yml#L1-L69), [.github/workflows/ci.yml:1-24](https://github.com/reeper316099/OutbreakScope/blob/main/.github/workflows/ci.yml#L1-L24), [RELEASING.md:1-14](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md#L1-L14)*

For details, see [CI and Release Automation](8.3-CI-and-Release-Automation).

---

## 8.4 Documentation Assets

Visual assets supporting the repository documentation—such as screenshots under [docs/screenshots](https://github.com/reeper316099/OutbreakScope/blob/main/docs/screenshots), animated UI walkthroughs (`demo.gif`), and social sharing previews (`social-preview.png`)—provide essential onboarding context and visual references for the desktop application.

For details, see [Documentation Assets](8.4-Documentation-Assets).

---
