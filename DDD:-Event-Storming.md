# DDD: Event Storming (Event Sequence) v3.3
**Standalone Execution Ecosystem, Centralized Result Resolution & Smart Diagnostics**

This document maps the domain events for the **Kontrakt Standalone Framework**. It reflects the **Two-Phase Lifecycle (ADR-020)** and explicitly distinguishes between **User Configuration Errors** (`KontraktConfigurationException`) and **Framework Internal Bugs** (`KontraktInternalException`).

## 1. Discovery & Initialization Phase
*(This phase boots the framework and uses `TestDiscoverer` to create specifications.)*

1.  **`KontraktLauncherInvoked`** **[Entry Point]**
    * **Description:** The framework is started (CLI/Gradle).
    * **Actor:** `KontraktTestEngine`.

2.  **`ClasspathScanned`**
    * **Description:** `ClasspathScanner` finds classes annotated with `@KontraktTest` or interfaces with `@Contract`.
    * **Source:** `TestDiscovererImpl.kt`.

3.  **`DependencyStrategiesResolved`**
    * **Description:** `TestDiscoverer` determines the `MockingStrategy` (Real, StatelessMock, StatefulFake) for each parameter.
    * **Artifact:** `DependencyMetadata`.

4.  **`TestSpecificationCreated`**
    * **Description:** A valid `TestSpecification` aggregate is assembled with the Target and its `TestMode`.
    * **Source:** `TestSpecification.create()`.

5.  **`TestDescriptorRegistered`**
    * **Description:** The specification is converted into a `KontraktTestDescriptor` for the execution engine.
    * **Source:** `KontraktTestEngine.discover()`.

---

## 2. The Execution Lifecycle (Two-Phase Strategy)

### Phase 1: Setup (The Assembly)
*(Orchestrated by `TestExecution` calling `TestInstanceFactory`. Failure here is fatal.)*

1.  **`ExecutionAttemptStarted`**
    * **Description:** `TestExecution.execute()` is called. The `AtomicBoolean` lock is set.

2.  **`InstanceFactoryInvoked`**
    * **Description:** `TestInstanceFactory.create(spec)` begins building the object graph.

3.  **`RecursiveGenerationAttempted`**
    * **Description:** `FixtureGenerator` tries to generate dependencies (Strings, Primitives, Objects).
    * **Logic:** Uses `GenerationContext` to track recursion history.

4.  **FAILURE BRANCH (Terminal Events)**
    * **Case A: `SetupFailedByUser`**
        * **Condition:** `KontraktConfigurationException` is thrown (e.g., Circular Dependency, Invalid Annotation).
        * **Blame:** **USER**.
        * **Action:** Execution halts. `TestStatus.ExecutionError` is set.
    * **Case B: `SetupFailedByFramework`**
        * **Condition:** `KontraktInternalException` (or unexpected RuntimeException) is thrown.
        * **Blame:** **FRAMEWORK**.
        * **Action:** Execution halts. `TestStatus.ExecutionError` is set.

5.  **`EphemeralContextInitialized`**
    * **Description:** Success. The `EphemeralTestContext` holds the `targetInstance` and `dependencies`.
    * **Source:** `EphemeralTestContext.kt`.

### Phase 2: Execution (The Run)
*(Orchestrated by `TestScenarioExecutor` & Interceptors. Failures here are Logic/Assertion errors.)*

6.  **`ScenarioExecutorStarted`**
    * **Description:** `TestScenarioExecutor.executeScenarios(context)` is called.

7.  **`TargetMethodInvoked`**
    * **Description:** The executor invokes `context.targetMethod` via reflection.

8.  **`ExceptionCaught`** / **`ReturnCaptured`**
    * **Description:** The interceptor (conceptually `ResultResolver`) catches the raw outcome.

9.  **`CoordinatesMined`** **[Core Feature - ADR-020]**
    * **Description:** `ExceptionUtils` extracts the **File and Line Number**.
    * **Policy:**
        * **Failure:** Deep stack trace analysis.
        * **Success:** Lazy lookup (unless `TraceMode` is ON).

10. **`StackTraceFiltered`** **[Core Feature - ADR-020]**
    * **Description:** Internal frames (`execution.*`, `reflect.*`) are removed from the exception to reduce noise.

11. **`ResultNormalized`**
    * **Description:** The raw result is wrapped into an `AssertionRecord`.
    * **Artifact:** `AssertionRecord` (Status: PASSED / FAILED / ERROR).

### Teardown
12. **`ExecutionFinished`**
    * **Description:** `TestResult` is returned containing the duration and records. `EphemeralTestContext` is discarded.

---

## 3. Reporting & Export Phase
*(The framework processes the `TestResult`.)*

1.  **`ResultLogged`**
    * **Description:** `KontraktTestEngine` logs the outcome using `KotlinLogging`.

2.  **`FailureCardRendered`**
    * **Description:** The reporter formats the output based on the Exception type (`Exceptions.kt`).
    * **Logic (Blame Assignment):**
        * `ContractViolationException` -> **Contract Violation** (Expected vs Actual).
        * `KontraktConfigurationException` -> **Configuration Error** (User hint).
        * `KontraktInternalException` -> **Internal Framework Error** (Bug Report Link).

3.  **`EngineExecutionListenerNotified`**
    * **Description:** The result is communicated back to the platform (JUnit Platform or Console).