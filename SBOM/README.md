# SBOM GitHub Actions Workflow

This folder includes a GitHub Actions workflow for generating a **Software Bill of Materials (SBOM)** in CycloneDX format and uploading it as a GitHub Actions artifact.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/sbom-as-artifact.yml
```

## 🚀 What It Does

This workflow:

1. Runs on `pull_request` events and can also be triggered manually via `workflow_dispatch`.
2. Checks out the repository.
3. Caches Gradle dependencies to speed up subsequent runs.
4. Sets up Java Development Kit (JDK) version 17 using the Temurin distribution.
5. Installs `xsltproc` to enable XML-to-HTML conversion.
6. Generates the SBOM in XML and JSON format via `./gradlew cyclonedxBom`.
7. Converts the XML SBOM to HTML using the XSL stylesheet at `sbom/cyclonedx-xml-to-html.xslt`.
8. Bundles the `.xml`, `.json`, and `.html` files into a `.zip` artifact named `sbom-<branch>-<timestamp>`.
9. Uploads the artifact via `actions/upload-artifact@v7`.

## ⚙️ Requirements

### CycloneDX Gradle plugin

The `cyclonedxBom` Gradle task must be available in the target project. Add the plugin to your `build.gradle` (or `build.gradle.kts`):

```kotlin
plugins {
    id("org.cyclonedx.bom") version "<version>"
}
```

See the [CycloneDX Gradle plugin](https://github.com/CycloneDX/cyclonedx-gradle-plugin) for the latest version and full configuration options.

### XSL stylesheet

An XSL stylesheet must be present at `sbom/cyclonedx-xml-to-html.xslt` in the target project root. This file is used to transform the generated `bom.xml` into a human-readable HTML report.
