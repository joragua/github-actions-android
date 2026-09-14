# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a reference/template repository containing reusable GitHub Actions workflow files for Android projects. There is no application to build or test locally — the content is purely YAML workflow templates and their accompanying READMEs.

## Repository Structure

Each workflow lives in its own top-level directory alongside a `README.md` that explains how to drop it into a target project:

| Directory | Trigger | Purpose |
|---|---|---|
| `Android Unit Tests/` | `pull_request` | Build with `assembleDebug`, run unit tests per flavor |
| `Android Instrumented Tests/` | `pull_request` | Run instrumented tests via `reactivecircus/android-emulator-runner@v2` on API 33 |
| `Detekt/` | `pull_request` | Static analysis via `./gradlew detekt` |
| `Conventional Commits/` | `pull_request` (opened/reopened/synchronize) | Validate commit messages via `webiny/action-conventional-commits@v1.4.2` |
| `Calens Changelog/` | `push` | Auto-generate `CHANGELOG.md` via `actionhippie/calens@v1.14.2` |
| `SBOM/` | `pull_request` + `workflow_dispatch` | Generate CycloneDX SBOM and upload as artifact |
| `.github/workflows/` | `workflow_dispatch` | Repo-internal: update README timestamp |

## Key Conventions

**All workflows** targeting Android use:
- JDK 17 (Temurin distribution) via `actions/setup-java@v6`
- Gradle caching via `gradle/actions/setup-gradle@v6`
- `actions/checkout@v7`

**Conventional Commits**: `fetch-depth: 25` limits how far back commit validation looks. Commit types in use across this repo: `feat`, `fix`, `docs`, `build`.

**Detekt configuration** (`Detekt/detekt-configuration.yml`): `maxIssues: 0` (zero-tolerance). The `formatting` rule set is disabled — formatting is expected to be handled separately (e.g. ktlint). Notable active checks: coroutines, empty-blocks, exceptions, naming, performance, potential-bugs, style.

**Workflows that commit back** (Calens, Update README) require a `GH_PAT` repository secret (Personal Access Token). The Calens workflow uses `persist-credentials: false` on checkout to avoid conflicts with the commit step.

**SBOM workflow**: Requires `cyclonedxBom` Gradle task (CycloneDX plugin) and an XSL stylesheet at `sbom/cyclonedx-xml-to-html.xslt` in the target project. Outputs `.xml`, `.json`, and `.html` bundled into a `.zip` artifact with a branch+timestamp name.

**Unit Tests flavor placeholder**: The `./gradlew test<flavor>UnitTest` command in `android-unit-tests.yml` is intentionally left as a template — consumers replace `<flavor>` with their actual build flavor (e.g. `testDemoDebugUnitTest`) or use `testDebugUnitTest` if no flavors are configured.

## Adding a New Workflow

1. Create a new top-level directory named after the workflow.
2. Add the `.yml` workflow file inside it (the target destination in a consumer project is `.github/workflows/<name>.yml`).
3. Add a `README.md` explaining what it does, how to place it, and any required configuration (secrets, Gradle plugins, etc.).
