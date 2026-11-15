# Build, Packaging, and Release

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [RELEASING.md](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md)
- [build/icon.icns](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.icns)
- [build/icon.ico](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.ico)
- [build/icon.png](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.png)
- [electron-builder.yml](https://github.com/reeper316099/OutbreakScope/blob/main/electron-builder.yml)

</details>



## Purpose and Scope

This page provides a high-level overview of the build tooling, application packaging configurations, release automation workflows, and documentation asset management for OutbreakScope. OutbreakScope uses `electron-builder` to bundle the compiled application into standalone installers and portable binaries across multiple operating platforms, driven by automated CI/CD pipelines on GitHub Actions.

For detailed technical breakdowns, see the respective child pages:
- [Packaging and Icons](8.1-Packaging-and-Icons)
- [CI and Release Automation](8.2-CI-and-Release-Automation)
- [Documentation Assets](8.3-Documentation-Assets)

---

## 8.1 Packaging and Icons

Application packaging is configured via [electron-builder.yml](https://github.com/reeper316099/OutbreakScope/blob/main/electron-builder.yml) [electron-builder.yml:1-50](https://github.com/reeper316099/OutbreakScope/blob/main/electron-builder.yml#L1-L50), which defines build targets, file inclusion lists, ASAR archiving, and publisher metadata for Windows, macOS, and Linux. Platform-specific icon assets (`icon.ico`, `icon.icns`, `icon.png`) are located in the `build/` directory [build/icon.png:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.png#L1), [build/icon.icns:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.icns#L1), [build/icon.ico:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.ico#L1) and generated or validated using helper scripts like [tools/make-icons.cjs](https://github.com/reeper316099/OutbreakScope/blob/main/tools/make-icons.cjs).

Target formats include NSIS setup installers and portable executables for Windows, DMG disk images supporting both `arm64` and `x64` architectures for macOS, and AppImage/deb packages for Linux distributions [electron-builder.yml:20-49](https://github.com/reeper316099/OutbreakScope/blob/main/electron-builder.yml#L20-L49).

```mermaid
graph TD
    sub0["Natural Language Space"] --> Code0["Code Entity Space"]
    sub0 --> sub1["Windows Installer Target"]
    sub0 --> sub2["macOS Disk Image Target"]
    sub0 --> sub3["Linux Package Target"]
    sub0 --> sub4["Icon Assets"]

    sub1 --> Code1["electron-builder.yml:win"]
    sub2 --> Code2["electron-builder.yml:mac"]
    sub3 --> Code3["electron-builder.yml:linux"]
    sub4 --> Code4["build/icon.ico & build/icon.icns & build/icon.png"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [electron-builder.yml:1-49](https://github.com/reeper316099/OutbreakScope/blob/main/electron-builder.yml#L1-L49), [build/icon.png:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.png#L1), [build/icon.icns:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.icns#L1), [build/icon.ico:1-1](https://github.com/reeper316099/OutbreakScope/blob/main/build/icon.ico#L1)*

For details, see [Packaging and Icons](8.1-Packaging-and-Icons).

---

## 8.2 CI and Release Automation

The continuous integration and release pipeline enforces strict quality gates before any distribution artifact is published. As outlined in [RELEASING.md](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md), local checks and CI workflows require successful linting, TypeScript typechecking, unit tests, and headless `xvfb` end-to-end tests [RELEASING.md:5-10](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md#L5-L10). 

Pushing a semver version tag (`v*`) triggers the release workflow on GitHub Actions, which parallelizes builds across Ubuntu, Windows, and macOS runners, generates SHA256 checksums, and publishes signed or unsigned installers directly to GitHub Releases [RELEASING.md:24-34](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md#L24-L34).

```mermaid
graph TD
    sub0["Natural Language Space"] --> Code0["Code Entity Space"]
    sub0 --> sub1["Local Verification & Tests"]
    sub0 --> sub2["Tagging & Release Workflow"]

    sub1 --> Code1["RELEASING.md:npm_ci_lint_typecheck_test"]
    sub2 --> Code2["RELEASING.md:git_tag_and_release"]

    classDef default fill:#fff,stroke:#000,stroke-width:1px;
```
*Sources: [RELEASING.md:1-45](https://github.com/reeper316099/OutbreakScope/blob/main/RELEASING.md#L1-L45)*

For details, see [CI and Release Automation](8.2-CI-and-Release-Automation).

---

## 8.3 Documentation Assets

Visual assets supporting the repository documentation—such as UI screenshots, `demo.gif`, and `social-preview.png`—are managed under the `docs/` structure. These files provide visual context for user onboarding, architecture wikis, and social card previews. They are periodically refreshed using automated capture scripts or manual verification checklists.

For details, see [Documentation Assets](8.3-Documentation-Assets).

---
