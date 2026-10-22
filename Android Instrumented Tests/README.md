# Android Instrumented Tests GitHub Actions Workflow

This folder includes a GitHub Actions workflow for running **Android instrumented tests** automatically when a pull request is opened.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/android-instrumented-tests.yml
```

## 🚀 What It Does

This workflow:

1. Runs on all `pull_request` events.
2. Checks out the repository.
3. Sets up Java Development Kit (JDK) version 17 using the Temurin distribution.
4. Configures KVM for hardware acceleration.
5. Runs instrumented tests on a virtual emulator (API 33, `google_apis` target, `x86_64` architecture, Pixel profile) via `reactivecircus/android-emulator-runner@v2`.
