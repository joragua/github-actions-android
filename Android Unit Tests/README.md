# Android Unit Tests GitHub Actions Workflow

This folder includes a GitHub Actions workflow for running **Android unit tests** automatically when a pull request is opened.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/android-unit-tests.yml
```

## 🚀 What It Does

This workflow:

1. Runs on all `pull_request` events.
2. Checks out the repository.
3. Sets up Java Development Kit (JDK) version 17 using the Temurin distribution.
4. Configures Gradle with caching to improve build speed.
5. Builds the project using the `assembleDebug` task.
6. Runs unit tests for a specified build flavor.

## ✅ Example

If you're using a flavor called `demo`, update the last workflow step:

```yaml
- name: Run unit tests
  run: ./gradlew testDemoDebugUnitTest
```

If you are not using flavors, the last step must be:

```yaml
- name: Run unit tests
  run: ./gradlew testDebugUnitTest
```
