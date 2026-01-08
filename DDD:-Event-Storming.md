# DDD: Event Storming (Event Sequence) v3.3
**Standalone Execution Ecosystem, Centralized Result Resolution & Smart Diagnostics**

This document maps the domain events for the **Kontrakt Standalone Framework**. It reflects the **Two-Phase Lifecycle (ADR-020)**, explicitly distinguishes between **User Configuration Errors** and **Framework Internal Bugs**, and includes the **Smart Stack Trace Filtering** pipeline.

## 1. Discovery & Initialization Phase
*(This phase boots the framework, loads user settings, and finds what to test.)*

1.  **`KontraktLauncherInvoked`** **[Entry Point]**
    * **Description:** The framework is started by the CLI, Gradle Plugin, or IDE.
    * **Data:** Target classes to test, path to the configuration file.

2.  **`ReportingConfigurationLoaded`**
    * **Description:** The framework loads user preferences (e.g., "Trace Mode", "Archive Mode", "Verbosity").
    * **Outcome:** A `ReportingConfiguration` object is ready.

3.  **`TestRunInitialized`**
    * **Description:** The framework creates a blank "Report Card" (`TestRun`) to track the session.

4.  **`ClasspathScanned`**
    * **Description:** The `TestDiscoverer` scans scope to find `@KontraktTest` or `@Contract` candidates.

5.  **`ComplianceStrategySelected`**
    * **Description:** The framework assigns strategies (e.g., `InterfaceContractStrategy`) and parses annotations into `ContractClause` objects.

6.  **`ExecutionPlanFinalized`**
    * **Description:** A final list of `TestSpecification`s is sorted and ready to run.

---

## 2. The Execution Lifecycle (Two-Phase Strategy)

### Phase 1: Setup (The Assembly)
*(Orchestrated by `KontraktTestEngine`. This phase builds the environment.)*

1.  **`ScenarioStarted`**
    * **Description:** The engine picks the next specification.

2.  **`DependencyGraphAnalyzed`**
    * **Description:** `TestInstanceFactory` determines required dependencies and strategies (Real vs Mock).

3.  **`FixtureGenerationAttempted`**
    * **Description:** The `FixtureGenerator` attempts to create objects, handling internal fallbacks (Real -> Mock).

4.  **FAILURE BRANCH (Terminal Events)**
    * **Case A: `SetupFailedByUserConfiguration`**
        * **Condition:** Known issues like `CircularDependencyException`, `InvalidAnnotation`, or `ConstructorException`.
        * **Blame:** **USER**.
        * **Action:** Skips Phase 2. Marks result as **Setup Failure**.
    * **Case B: `FrameworkInternalErrorDetected`**
        * **Condition:** Unexpected runtime exceptions (e.g., `NullPointerException` inside framework logic, `IndexOutOfBounds`).
        * **Blame:** **FRAMEWORK**.
        * **Action:** Skips Phase 2. Marks result as **Internal Error**.
        * **Payload:** Includes a "Please Report This Bug" flag.

5.  **`EphemeralContextReady`**
    * **Description:** Success. The `EphemeralTestContext` is fully instantiated and ready for the Execution Phase.

### Phase 2: Execution (The Run)
*(Orchestrated by `ResultResolverInterceptor`. Failures here are Logic/Assertion errors.)*

6.  **`InterceptorChainEntered`**
    * **Description:** Control is passed to the `ResultResolverInterceptor`.

7.  **`InteractionSimulated`**
    * **Description:** The `DefaultScenarioExecutor` invokes the target method via reflection.

8.  **`ExceptionCaught`** / **`ExecutionFinished`**
    * **Description:** The interceptor catches any thrown exception (Failure) or receives a return value (Success).

9.  **`CoordinatesMined`** **[Core Feature - ADR-020]**
    * **Description:** `ExceptionUtils` analyzes the stack trace or reflection data to find the exact **File and Line Number**.
    * **Policy:**
        * **On Failure:** Performs deep stack trace analysis to find the exact crash line.
        * **On Success:** Performs "Lazy" lookup (Method Name only) unless `TraceMode` is active.

10. **`StackTraceFiltered`** **[Core Feature - ADR-020]**
    * **Description:** The framework programmatically removes internal noise from the exception stack trace.
    * **Policy:**
        * **Standard Mode:** Removes `execution.*`, `reflect.*`, `sun.*` frames.
        * **Debug Mode:** Keeps full trace for internal debugging.

11. **`SnapshotSynthesized`**
    * **Description:** The framework reconstructs the executed arguments into a copy-pasteable code string.

12. **`ResultNormalized`**
    * **Description:** The interceptor wraps the sanitized data into a standardized `AssertionRecord`.
    * **Data:** Contains the *Filtered Trace*, *Blame Category*, and *Coordinates*.

### Teardown
13. **`ContextDiscarded`**
    * **Description:** The `EphemeralTestContext` is destroyed to prevent test pollution.

---

## 3. Reporting & Export Phase
*(The framework processes the normalized results and presents them based on Blame.)*

1.  **`ResultFiltered`**
    * **Description:** Applies user policies (e.g., "Hide Successes").

2.  **`FailureCardRendered`**
    * **Description:** Formats the raw data into a structured visualization.
    * **Logic (Blame Assignment Presentation):**
        * **Assertion Failure (User):** Renders "Expected vs Actual" diff.
        * **Setup Failure (User):** Renders "Configuration Error" with a hint (e.g., "Circular Ref at User -> Order").
        * **Internal Error (Framework):** Renders **"💥 KONTRAKT INTERNAL ERROR"** banner with a GitHub Issue link and specific version info.

3.  **`RealTimeViewUpdated`**
    * **Console:** Prints the Failure Card with ANSI colors.
    * **IDE:** Sends service messages (e.g., `##teamcity[...]`) with the *Filtered Stack Trace* to ensure the IDE links to User Code, not Framework Code.

4.  **`TestRunFinished`**
    * **Description:** All scenarios processed.

5.  **`ReportExported`**
    * **Description:** Generates `kontrakt-result.json` and `index.html`.

6.  **`ProcessTerminated`**
    * **Description:** Exits with status code 0 (Success) or 1 (Failure).