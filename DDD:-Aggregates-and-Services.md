# DDD: Aggregates and Services (v3.2)

This document maps the core tactical patterns implementation within the **Kontrakt** framework. It serves as the source of truth for the responsibilities and consistency rules of our domain's Aggregates and Domain Services.

## Aggregates in Kontrakt

Aggregates are clusters of domain objects treated as a single unit, ensuring consistency through the Aggregate Root.

### 1. The `TestSpecification` Aggregate
*(Package: `discovery.domain.aggregate`)*

* **Context:** Discovery & Planning
* **Aggregate Root:** `TestSpecification`
* **Responsibility:** Represents the immutable "Blueprint" or "Mission Plan" for a test. It binds the target class to its execution mode and defines the dependency graph required for instantiation.
* **Composition:**
    * `DiscoveredTestTarget` (Value Object): Metadata about the SUT (System Under Test).
    * `Set<TestMode>` (Value Object): Defines how the test runs (e.g., `ContractAuto`, `UserScenario`).
    * `List<DependencyMetadata>` (Value Object): Defines strategy (`Real`, `Mock`, `Fake`) per constructor parameter.
    * `seed` (Value Object): The random seed used for deterministic reproduction.
* **Invariants:**
    * `modes` cannot be empty.
    * `requiredDependencies` must match the target's primary constructor parameters.
    * The specification is immutable once created.

### 2. The `TestExecution` Aggregate
*(Package: `execution.domain.aggregate`)*

* **Context:** Execution
* **Aggregate Root:** `TestExecution`
* **Responsibility:** Orchestrates the **Two-Phase Lifecycle** of a single simulation. It manages the isolated environment and ensures resources are created and destroyed atomically.
* **Collaborators (Services):**
    * **`TestInstanceFactory`:** Responsible for **Phase 1 (Setup)** assembly.
    * **`TestScenarioExecutor`:** Responsible for **Phase 2 (Execution)** logic.
* **Core Behaviors:**
    * `execute()`:
        1.  **Phase 1 (Setup):** Calls `TestInstanceFactory.create()` to build the `EphemeralTestContext`. **Fails Fast** on configuration errors (`KontraktConfigurationException`).
        2.  **Phase 2 (Execution):** Delegates control to `TestScenarioExecutor`.
        3.  **Result Normalization:** Captures the outcome as `TestResult` containing `AssertionRecord`s.
        4.  **Async Emission:** Emits the result to listeners (JUnit Platform / Console). 
        5.  **Teardown:** Discards the `EphemeralTestContext`.
* **Invariants:**
    * An execution instance is single-use (guaranteed by `AtomicBoolean`).
    * Phase 2 cannot start if Phase 1 fails (Setup Failure).
    * The `EphemeralTestContext` must never leak outside the `execute()` scope.

### 3. The `TestRun` Aggregate
*(Package: `reporting.domain.aggregate`)*

* **Context:** Reporting
* **Aggregate Root:** `TestRun` (Conceptual)
* **Responsibility:** Represents the **Session State** of the current test suite execution. It aggregates **Asynchronous Events** into a coherent statistical view.
* **Composition:**
    * `RunId` (Value Object): Unique identifier for the session.
    * `ReportingConfiguration` (Value Object): Policies for filtering, archiving, and trace verbosity.
    * `List<AssertionRecord>` (Entity): The collection of detailed results.
* **Core Behaviors:**
    * `recordResult(TestResult)`: Appends a result and updates statistics (Total/Fail/Time).
    * `finalizeRun()`: Closes the session and triggers the export.
* **Invariants:**
    * Statistics (Total/Fail) must always match the sum of `AssertionRecord`s.

---

## Domain Services in Kontrakt

Stateless services that encapsulate domain logic involving multiple aggregates or complex algorithms.

### 1. Discovery Services

* **`TestDiscoverer`**
    * **Responsibility:** Coordinates classpath scanning and specification creation.
    * **Logic:**
        * Uses `ClasspathScanner` to find `@KontraktTest` classes or `@Contract` interfaces.
        * Delegates to `ScanScope` to filter candidates.
        * Resolves `MockingStrategy` for dependencies via `DependencyMetadata`.

### 2. Execution Services (The Engine)

* **`TestInstanceFactory` (The Assembler)**
    * **Responsibility:** Orchestrates **Phase 1 (Setup)**. Acts as a **Micro-DI Container**.
    * **Logic:**
        * **User Guard:** Detects `KontraktConfigurationException` (e.g., Circular Dependency) and halts execution.
        * **Delegation:** Delegates object creation to `FixtureGenerator`.

* **`FixtureGenerator` (The Generator)**
    * **Responsibility:** The brain of the **Generative Testing** system.
    * **Logic:**
        * **Swallow & Retry Policy:** Catches internal exceptions (e.g., "Constructor Failed") to trigger **Generative Fallbacks** (e.g., switch to Mock).
        * **Recursive Control:** Uses `GenerationContext` to track history and prevent infinite loops.
        * **Fatal Throw:** Only throws `GenerationFailedException` if *all* strategies fail.

* **`ResultResolverInterceptor` (The Central Brain)**
    * **Responsibility:** The top-level interceptor responsible for **Result Normalization** and **Error Handling** during Phase 2.
    * **Logic:**
        * **Coordinate Mining:** Uses `ExceptionUtils` to extract `File:Line` from stack traces.
        * **Lazy Resolution:** Optimizes success cases by skipping expensive reflection unless `TraceMode` is active.
        * **Blame Assignment:** Classifies errors as **User Fault** (`KontraktConfigurationException`, `ContractViolationException`) or **Framework Fault** (`KontraktInternalException`).

* **`StackTraceFilter` (The Sanitizer)**
    * **Responsibility:** Cleans up stack traces before they are embedded in the result.
    * **Logic:** Programmatically removes frames belonging to `execution.*`, `java.lang.reflect.*`, and `sun.*` to reduce noise.

* **`TestScenarioExecutor` (The Runner)**
    * **Responsibility:** Performs the actual `method.invoke()`.
    * **Logic:** **Pure Execution.** It does *not* catch exceptions. It lets them bubble up to the `ResultResolverInterceptor`.

### 3. Reporting Services

* **`FailureCardRenderer`**
    * **Responsibility:** Transforms raw `AssertionRecord` data into visual output based on **Blame**.
    * **Logic:**
        * **User Fault:** Renders "Expected vs Actual" or "Configuration Error" cards.
        * **Framework Fault:** Renders the **"Internal Error Banner"** requesting a bug report.
        * **Deep Linking:** Generates clickable links using the mined coordinates.

* **`ReportExporter`**
    * **Responsibility:** Handles I/O for final reports.
    * **Logic:** Renders the Dashboard (`index.html`) and CI/CD XMLs based on `TestRun` data.