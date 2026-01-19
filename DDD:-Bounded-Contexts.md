# DDD: Bounded Contexts in Kontrakt (v0.5.0)

The **Kontrakt** framework is architecturally divided into three distinct Bounded Contexts. These boundaries reflect the separation between **Decision** (Discovery), **Simulation** (Execution), and **Communication** (Reporting).

## 1. Discovery Context (Decision & Planning)
*(Package: `kotlin/discovery`)*

This context is responsible for "Preparing the Mission." It performs static analysis on the codebase to determine *what* to test and *how*, producing an immutable blueprint.

* **Core Responsibilities:**
    * **Scoped Scanning:** Scans the target scope (`ScanScope`) using `ClassGraph` via the `ScannerAdapter` to locate candidates (`@KontraktTest`, `@Contract`, `@DataContract`).
    * **Test Mode Determination:** Classifies targets into execution modes:
        * **`UserScenario`**: Manual test methods.
        * **`ContractAuto`**: Interface compliance verification.
        * **`DataCompliance`**: Data class integrity and constraint validation.
    * **Dependency Strategy Selection:** Dynamically determines whether to use **Mocking** (for Interfaces) or **Generation** (for Classes) for each dependency.
    * **Specification Assembly:** Assembles the `DiscoveredTestTarget` and `DependencyMetadata` into an immutable **`TestSpecification`**.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `TestDiscoverer`, `ScanScope`, `Candidate`
    * `TestSpecification`, `TestMode` (`ContractAuto`, `UserScenario`, `DataCompliance`)
    * `DependencyMetadata`, `MockingStrategy`
* **Interactions:** Produces `TestSpecifications` consumed by the Execution Context.

---

## 2. Execution Context (The Generative Simulation Engine)
*(Package: `kotlin/execution`)*

This context is the heart of the framework. It operates as a **Generative Simulation Engine** that splits the lifecycle into two distinct phases: **Setup (Assembly)** and **Execution (Interceptor Pipeline)**.

* **Core Responsibilities:**

    ### 🏭 Phase 1: Generative Assembly (Setup)
    * **Orchestration (`TestInstanceFactory`):** Orchestrates the creation of the SUT (System Under Test) and its dependency graph.
    * **Automated Fixture Generation (`FixtureGenerator`):**
        * **Strategy Registry:** Selects the appropriate `TypeGenerator` (String, Int, Object) for each field.
        * **Recursion Guard:** Detects cycles in `GenerationContext.history` and triggers the **Fallback Mock** mechanism.
    * **Distinguished Failure Handling:**
        * **Setup Failure:** Flags `KontraktConfigurationException` (User fault).
        * **Internal Error:** Flags `KontraktInternalException` (Framework fault).

    ### ⚡ Phase 2: Intercepted Execution Pipeline
    * **Interceptor Topology (`ScenarioExecutionChain`):** Manages a pipeline of middlewares (`Auditing`, `ResultResolver`).
    * **Auditing (`AuditingInterceptor`):** Captures `TraceEvent`s and flushes them to the `TraceSink` (File/Memory).
    * **Centralized Result Resolution (`ResultResolverInterceptor`):**
        * **The Brain:** Catches exceptions and determines the final `TestStatus`.
        * **Coordinate Mining:** Uses `ExceptionUtils` to extract the exact **File:Line**.
    * **Pure Execution (`TestScenarioExecutor`):** The terminal component that performs the actual `method.invoke()`.
    * **Compliance Verification (`DataComplianceExecutor`):** Executes structural and constraint validation for `@DataContract` targets.

* **Primary Aggregate:** `TestExecution` / `EphemeralTestContext`
* **Ubiquitous Language:**
    * **Phase 1 (Assembly)**, **Phase 2 (Run)**
    * `FixtureGenerator`, `TypeGenerator`, `GenerationContext`
    * `InterceptorChain`, `ResultResolver`, `Auditing`
    * `AssertionRecord`, `TestStatus`
* **Interactions:** Emits a finalized `TestResult` to the Reporting Context.

---

## 3. Reporting Context (Broadcasting & Diagnosis)
*(Package: `kotlin/reporting`)*

This context is responsible for **Broadcasting, Rendering, and Blame Assignment**. It acts as the "Lens" through which the user sees the execution, ensuring clarity by hiding framework complexity.

* **Core Responsibilities:**
    * **Broadcasting Strategy:** Uses `BroadcastingResultPublisher` to multicast results to multiple sinks (Console, File, etc.) simultaneously.
    * **Blame Assignment:** Determines how to present the failure based on the exception type:
        * **Contract Violation:** Assertion failed (Expected vs Actual).
        * **Configuration Error:** User setup error.
        * **Framework Bug:** Internal runtime error.
    * **Smart Stack Trace Filtering:**
        * **Noise Reduction:** Strips internal framework frames (e.g., `execution.*`, `reflect.*`) via `ExceptionUtils`.
        * **Focus:** Ensures the top-most visible frame is the user's test code.
    * **Artifact Generation:**
        * **Console Reporter:** Renders ANSI-colored dashboards using `ConsoleTheme`.
        * **JSON Reporter:** Serializes `TestResult` into structured files for CI/CD integration.

* **Primary Aggregate:** `TestResult` (View Model)
* **Ubiquitous Language:**
    * `Broadcaster`, `Publisher`
    * `Failure Card`, `Blame Assignment`
    * `Smart Filter`, `Trace Cleaning`
    * `ConsoleReporter`, `JsonReporter`
* **Interactions:** Consumes `TestResult` from Execution and handles side-effects (IO/Logging).