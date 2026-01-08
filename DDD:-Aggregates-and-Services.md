# DDD: Aggregates and Services (v3.1)

**Updated for ADR-020 (Two-Phase Lifecycle & Centralized Resolution)**

This document maps the core tactical patterns implementation within the **Kontrakt** framework. It serves as the source of truth for the responsibilities and consistency rules of our domain's Aggregates and Domain Services.

## Aggregates in Kontrakt

Aggregates are clusters of domain objects treated as a single unit, ensuring consistency through the Aggregate Root.

### 1. The `TestSpecification` Aggregate
*(Package: `discovery.domain.aggregate`)*

* **Context:** Discovery & Planning
* **Aggregate Root:** `TestSpecification`
* **Responsibility:** Represents the immutable "Blueprint" or "Mission Plan" for a test. It binds the target class to its **Laws (ContractClauses)** and defines the dependency graph required for instantiation.
* **Composition:**
    * `DiscoveredTestTarget` (Value Object): Metadata about the SUT (System Under Test).
    * `List<ContractClause>` (Value Object): The parsed, immutable list of rules (derived from annotations) that the target must obey.
    * `DependencyMetadata` (Value Object): Defines strategy (`Real`, `Mock`, `Fake`) per constructor parameter.
    * `ComplianceStrategy` (Value Object): The specific testing approach (e.g., `InterfaceContractStrategy`).
* **Invariants:**
    * A specification must have a resolved `ComplianceStrategy`.
    * All constructor dependencies must be resolved.
    * `ContractClause`s are immutable once parsed; they cannot change during execution.

### 2. The `TestExecution` Aggregate
*(Package: `execution.domain.aggregate`)*

* **Context:** Execution
* **Aggregate Root:** `TestExecution`
* **Responsibility:** Orchestrates the **Two-Phase Lifecycle** of a single simulation. It manages the isolated environment and ensures resources are created and destroyed atomically.
* **Collaborators (Services):**
    * **`TestInstanceFactory`:** Responsible for **Phase 1 (Setup)** assembly.
    * **`ResultResolverInterceptor`:** Responsible for **Phase 2 (Execution)** result normalization.
* **Core Behaviors:**
    * `execute()`:
        1.  **Phase 1 (Setup):** Calls `TestInstanceFactory` to build the `EphemeralContext`. **Fails Fast** on configuration errors.
        2.  **Phase 2 (Execution):** Delegates control to the `InterceptorChain`.
        3.  **Terminal Action:** The `DefaultScenarioExecutor` invokes the target method.
        4.  **Resolution:** Captures the outcome, mines coordinates, and emits `TestResultEvent`.
        5.  **Teardown:** Discards the `EphemeralContext`.
* **Invariants:**
    * An execution instance is single-use (cannot be re-run).
    * Phase 2 cannot start if Phase 1 fails.
    * The `EphemeralContext` must never leak outside the `execute()` scope.

### 3. The `TestRun` Aggregate
*(Package: `reporting.domain.aggregate`)*

* **Context:** Reporting
* **Aggregate Root:** `TestRun`
* **Responsibility:** Represents the **Session State** of the current test suite execution. It aggregates asynchronous events into a coherent statistical view.
* **Composition:**
    * `RunId` (Value Object): Unique identifier for the session.
    * `ReportingConfiguration` (Value Object): Policies for filtering, archiving, and trace verbosity.
    * `List<AssertionRecord>` (Entity): The collection of detailed results.
* **Core Behaviors:**
    * `recordResult(TestResultEvent)`: Appends a result and updates statistics (Total/Fail/Time).
    * `finalizeRun()`: Closes the session and triggers the export.
* **Invariants:**
    * Statistics (Total/Fail) must always match the sum of `AssertionRecord`s.
    * A `TestRun` cannot be modified after it is finalized.

---

## Domain Services in Kontrakt

Stateless services that encapsulate domain logic involving multiple aggregates or complex algorithms.

### 1. Discovery Services

* **`TestDiscoverer`**
    * **Responsibility:** Coordinates the classpath scanning and specification creation.
    * **Logic:** Uses `ClasspathScanner` to find candidates and delegates to `StrategySelector`.

* **`ClauseParser`**
    * **Responsibility:** The translator that converts raw Java/Kotlin Annotations into domain-rich **`ContractClause`** objects.
    * **Logic:** Maps annotations (e.g., `@IntRange`) to standardized logical predicates.

### 2. Execution Services (The Engine)

* **`TestInstanceFactory` (The Assembler)**
    * **Responsibility:** Orchestrates **Phase 1 (Setup)**. Acts as a **Micro-DI Container**.
    * **Logic:**
        * **User Guard:** Detects `CircularDependency` or `InvalidConfiguration` and throws `SetupFailureException`.
        * **Delegation:** Delegates object creation to `FixtureGenerator`.

* **`FixtureGenerator` (The Generator)**
    * **Responsibility:** The brain of the **Generative Testing** system.
    * **Logic:**
        * **Swallow & Retry Policy:** Catches internal exceptions (e.g., "Constructor Failed") to trigger **Generative Fallbacks** (e.g., switch to Mock).
        * **Fatal Throw:** Only throws `GenerationFailedException` if *all* strategies fail.

* **`ResultResolverInterceptor` (The Central Brain)** **[New]**
    * **Responsibility:** The top-level interceptor responsible for **Result Normalization** and **Error Handling** during Phase 2.
    * **Logic:**
        * **Coordinate Mining:** Uses `ExceptionUtils` to extract `File:Line` from stack traces.
        * **Lazy Resolution:** Optimizes success cases by skipping expensive reflection unless `TraceMode` is active.
        * **Blame Assignment:** Classifies errors as **User Fault** (Assertion/Setup) or **Framework Fault** (Internal Error).

* **`StackTraceFilter` (The Sanitizer)** **[New]**
    * **Responsibility:** cleans up stack traces before they reach the user.
    * **Logic:** Programmatically removes frames belonging to `execution.*`, `java.lang.reflect.*`, and `sun.*`.

* **`DefaultScenarioExecutor` (The Runner)** **[Updated]**
    * **Responsibility:** Performs the actual `method.invoke()`.
    * **Logic:** **Pure Execution.** It does *not* catch exceptions. It lets them bubble up to the `ResultResolverInterceptor`.

* **`ContractValidator` (The Enforcer)**
    * **Responsibility:** Compares runtime values against `ContractClause`s.
    * **Logic:** Verification and Error Coding (e.g., `CONTRACT.RANGE.MAX_EXCEEDED`).

### 3. Reporting Services

* **`FailureCardRenderer`**
    * **Responsibility:** Transforms raw `AssertionRecord` data into visual output based on **Blame**.
    * **Logic:**
        * **User Fault:** Renders "Expected vs Actual" or "Configuration Error" cards.
        * **Framework Fault:** Renders the **"Internal Error Banner"** requesting a bug report.
        * **Deep Linking:** Generates clickable links using the mined coordinates.

* **`ReportExporter`**
    * **Responsibility:** Handles I/O for final reports.
    * **Logic:** Renders the Dashboard (`index.html`) and CI/CD XMLs.