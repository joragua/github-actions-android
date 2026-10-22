# Detekt GitHub Actions Workflow

This folder includes a GitHub Actions workflow for running **Detekt static analysis** automatically when a pull request is opened.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/detekt.yml
```

## 🚀 What It Does

This workflow:

1. Runs on all `pull_request` events.
2. Checks out the repository.
3. Sets up Java Development Kit (JDK) version 17 using the Temurin distribution.
4. Configures Gradle with caching to improve build speed.
5. Executes `./gradlew detekt`.

## ⚙️ Configuration

A Detekt configuration file is provided at `Detekt/detekt-configuration.yml`. Place it in your project and reference it in your Gradle Detekt setup.

Key settings:

- `maxIssues: 0` — zero-tolerance policy; any finding fails the build.
- `formatting` rule set is **disabled** — formatting is expected to be handled separately (e.g. ktlint).

Active rule sets:

| Rule set | Notable checks |
|---|---|
| `complexity` | `ComplexCondition`, `LongMethod`, `MethodOverloading` |
| `coroutines` | `GlobalCoroutineUsage`, `RedundantSuspendModifier`, `SleepInsteadOfDelay`, `SuspendFunWithFlowReturnType` |
| `empty-blocks` | All empty block variants (catch, class, function, if, etc.) |
| `exceptions` | `NotImplementedDeclaration`, `PrintStackTrace`, `SwallowedException`, `ThrowingExceptionsWithoutMessageOrCause` |
| `naming` | Class, function, variable, package, enum naming conventions |
| `performance` | `ArrayPrimitive`, `ForEachOnRange`, `SpreadOperator`, `UnnecessaryTemporaryInstantiation` |
| `potential-bugs` | `AvoidReferentialEquality`, `CastNullableToNonNullableType`, `EqualsWithHashCodeExist`, `UnsafeCast` |
| `style` | `ForbiddenComment` (`FIXME`, `STOPSHIP`, `TODO`), `ForbiddenMethodCall` (`print`/`println`), `MaxLineLength` (150), `UnusedPrivateMember`, `VarCouldBeVal` |
