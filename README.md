<p align="center">
  <img src="https://github.com/user-attachments/assets/f213e148-e63d-44c4-a9c4-ef595865b018#gh-dark-mode-only" width="500" alt="GitHub Actions for Android">
  <img src="https://github.com/user-attachments/assets/0cd651d3-d34f-4f33-bce5-088fe551de1b#gh-light-mode-only" width="500" alt="GitHub Actions for Android">
</p>

# GitHub Actions for Android

A collection of reusable GitHub Actions workflow templates for Android projects. Each workflow lives in its own directory alongside a `README.md` explaining how to drop it into a target project.

## Workflows

| Workflow | Trigger | File |
|---|---|---|
| [Android Unit Tests](#android-unit-tests) | `pull_request` | `Android Unit Tests/android-unit-tests.yml` |
| [Android Instrumented Tests](#android-instrumented-tests) | `pull_request` | `Android Instrumented Tests/android-instrumented-tests.yml` |
| [Detekt](#detekt) | `pull_request` | `Detekt/detekt.yml` |
| [Conventional Commits](#conventional-commits) | `pull_request` (opened/reopened/synchronize) | `Conventional Commits/conventional-commits.yml` |
| [Calens Changelog](#calens-changelog) | `push` | `Calens Changelog/calens.yml` |
| [SBOM](#sbom) | `pull_request` + `workflow_dispatch` | `SBOM/sbom-as-artifact.yml` |

---

## Android Unit Tests

Runs Android unit tests on every pull request.

**Destination:** `.github/workflows/android-unit-tests.yml`

**Steps:**
1. Checks out the repository.
2. Sets up JDK 17 (Temurin).
3. Configures Gradle with caching (`gradle/actions/setup-gradle@v6`).
4. Builds the project with `assembleDebug`.
5. Runs unit tests for the specified build flavor.

**Configuration:** Replace `<flavor>` in the last step with your actual flavor name:

```yaml
- name: Run unit tests
  run: ./gradlew testDemoDebugUnitTest
```

If you are not using flavors:

```yaml
- name: Run unit tests
  run: ./gradlew testDebugUnitTest
```

---

## Android Instrumented Tests

Runs Android instrumented tests on every pull request using an Android emulator.

**Destination:** `.github/workflows/android-instrumented-tests.yml`

**Steps:**
1. Checks out the repository.
2. Sets up JDK 17 (Temurin).
3. Configures KVM for hardware acceleration.
4. Runs instrumented tests on a virtual emulator (API 33) via `reactivecircus/android-emulator-runner@v2`.

---

## Detekt

Runs Detekt static analysis on every pull request.

**Destination:** `.github/workflows/detekt.yml`

**Steps:**
1. Checks out the repository.
2. Sets up JDK 17 (Temurin).
3. Configures Gradle with caching.
4. Executes `./gradlew detekt`.

**Configuration:** A Detekt configuration file is provided at `Detekt/detekt-configuration.yml`. Key settings:
- `maxIssues: 0` — zero-tolerance policy.
- `formatting` rule set is disabled (formatting is expected to be handled separately, e.g. ktlint).
- Active rule sets: coroutines, empty-blocks, exceptions, naming, performance, potential-bugs, style.

---

## Conventional Commits

Validates that all commit messages in a pull request follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.

**Destination:** `.github/workflows/conventional-commits.yml`

**Trigger:** `pull_request` events — opened, reopened, or synchronize.

**Steps:**
1. Checks out the repository with `fetch-depth: 25` to limit history lookups.
2. Validates commit messages using `webiny/action-conventional-commits@v1.4.2`.

---

## Calens Changelog

Automatically generates and commits a `CHANGELOG.md` on every push using [Calens](https://github.com/actionhippie/calens).

**Destination:** `.github/workflows/calens.yml`

**Steps:**
1. Checks out the repository (`persist-credentials: false`).
2. Runs `actionhippie/calens@v1.14.2` to generate the changelog.
3. Commits and pushes the updated `CHANGELOG.md` via `GuillaumeFalourd/git-commit-push@v1.3`.

**Requirements:**
- A `GH_PAT` repository secret (Personal Access Token) for the commit step.
- Configure the committer identity in the workflow file:

```yaml
- name: Commit files
  uses: GuillaumeFalourd/git-commit-push@v1.3
  with:
    email: devops@gmail.com
    name: devops
    commit_message: "docs: update calens changelog"
    access_token: ${{ secrets.GH_PAT }}
```

**Creating a GH_PAT secret:**
1. Go to **Settings > Developer Settings > Personal access token > Tokens (classic)**.
2. Click **Generate token (classic)**, set expiration and scopes, then generate.
3. Copy the token (shown only once).
4. In the target repository, go to **Settings > Secrets and variables > Actions > New repository secret**.
5. Name it `GH_PAT`, paste the token, and save.

---

## SBOM

Generates a Software Bill of Materials (SBOM) in CycloneDX format and uploads it as a GitHub Actions artifact.

**Destination:** `.github/workflows/sbom-as-artifact.yml`

**Trigger:** `pull_request` and `workflow_dispatch`.

**Steps:**
1. Checks out the repository.
2. Caches Gradle dependencies.
3. Sets up JDK 17 (Temurin).
4. Installs `xsltproc`.
5. Generates the SBOM via `./gradlew cyclonedxBom`.
6. Converts the XML SBOM to HTML using an XSL stylesheet.
7. Bundles `.xml`, `.json`, and `.html` into a `.zip` artifact named `sbom-<branch>-<timestamp>`.
8. Uploads the artifact via `actions/upload-artifact@v7`.

**Requirements:**
- The [CycloneDX Gradle plugin](https://github.com/CycloneDX/cyclonedx-gradle-plugin) must be configured in the target project to provide the `cyclonedxBom` task.
- An XSL stylesheet at `sbom/cyclonedx-xml-to-html.xslt` in the target project for the HTML conversion step.

---

## Common Setup

All Android workflows use:

| Tool | Version |
|---|---|
| `actions/checkout` | `v7` |
| `actions/setup-java` | `v6` (JDK 17, Temurin) |
| `gradle/actions/setup-gradle` | `v6` |
