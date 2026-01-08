# DDD: Bounded Contexts in Kontrakt (v3.3)

The **Kontrakt** framework is architecturally divided into the following Bounded Contexts. These boundaries reflect the separation between **Static Analysis** (Discovery), **Two-Phase Simulation** (Execution), and **Data-Rich Diagnosis** (Reporting).

## 1. Discovery & Planning Context
*(Package: `discovery`)*

This context is responsible for "Preparing the Mission." It analyzes the codebase to determine *what* to test and *how*, driven by the standalone Launcher.

* **Core Responsibilities:**
    * **Launcher Entry Point:** The `Launcher` receives arguments and triggers the discovery process.
    * **Scoped Scanning:** Scans the target scope (`ScanScope`) using `ClassGraph` via `ClasspathScanner` to locate candidates.
    * **Strategy Selection:** Dynamically determines the `MockingStrategy` (Real, StatelessMock, StatefulFake) for each dependency.
    * **Specification Assembly:** Assembles the `DiscoveredTestTarget` and `DependencyMetadata` into an immutable **`TestSpecification`**.
    * **Descriptor Registration:** Converts specifications into `KontraktTestDescriptor` for the execution engine.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `Launcher`, `ScanScope`, `ClasspathScanner`
    * `TestSpecification`, `TestMode` (`ContractAuto`, `UserScenario`)
    * `DiscoveredTestTarget`, `DependencyMetadata`, `MockingStrategy`
* **Interactions:** Produces `TestSpecifications` consumed by the Execution Context.

---

## 2. Execution Context (The Generative Simulation Engine)
*(Package: `execution`)*

This context is the heart of the framework. It operates as a **Generative Simulation Engine** that splits the lifecycle into two distinct phases: **Setup (Assembly)** and **Execution (Interceptor Pipeline)**.

* **Core Responsibilities:**

    ### 🏭 Phase 1: Generative Assembly (Setup)
    * **Automated Fixture Generation:** A sub-system (`FixtureGenerator`) that creates complex object graphs automatically using a "Swallow & Retry" fallback strategy via `GenerationRequest` and `GenerationContext`.
    * **Micro-DI Assembly (`TestInstanceFactory`):** Orchestrates the creation of the SUT (System Under Test).
    * **Distinguished Failure Handling:**
        * **User Configuration Guard:** Detects `KontraktConfigurationException` (e.g., Circular Dependency) and flags them as **`Setup Failure`**.
        * **System Integrity Check:** Catches `KontraktInternalException` (or unexpected runtime crashes) and flags them as **`Internal Error`**.

    ### ⚡ Phase 2: Intercepted Execution Pipeline
    * **Interceptor Topology:** Manages a flat list of interceptors to handle cross-cutting concerns.
    * **Centralized Result Resolution (`ResultResolverInterceptor`):**
        * **The Brain:** Catches all unhandled exceptions.
        * **Coordinate Mining:** Uses `ExceptionUtils` to analyze stack traces and identify the exact **File:Line**.
        * **Lazy Success:** Optimizes performance by skipping detailed metadata for successful tests unless `TraceMode` is active.
    * **Pure Execution (`TestScenarioExecutor`):** The terminal component that performs the actual `method.invoke()`.

    ### 🛡️ Runtime Validation
    * **Dynamic Behavior:** Verifies runtime values against constraints.
    * **Violation Handling:** Throws `ContractViolationException` containing the specific `AssertionRule` that failed.

* **Primary Aggregate:** `TestExecution`
* **Ubiquitous Language:**
    * **Phase 1 (Setup)**, **Phase 2 (Execution)**
    * `TestInstanceFactory`, `FixtureGenerator`, `RecursiveGenerator`
    * `ResultResolver`, `Coordinate Mining`, `EphemeralTestContext`
    * `TestScenarioExecutor`, `AssertionRule`
* **Interactions:** Emits `TestResult` containing `AssertionRecord`s to the Reporting Context.

---

## 3. Reporting Context (Diagnosis & Export)
*(Package: `reporting`)*

This context is responsible for **Analysis, Filtering, and Exporting**. It acts as the "Lens" through which the user sees the execution, ensuring clarity by hiding framework complexity.

* **Core Responsibilities:**
    * **Blame Assignment Strategy:** Determines how to present the failure based on the exception type:
        * **User Fault:** `KontraktConfigurationException` (Setup) or `ContractViolationException` (Assertion).
        * **Framework Fault:** `KontraktInternalException` (Bug).
    * **Smart Stack Trace Filtering:** **[Core Logic]**
        * **Noise Reduction:** Automatically strips internal framework frames (e.g., `execution.*`, `reflect.*`) from the stack trace.
        * **Focus:** Ensures the top-most visible frame is always the user's test code or the specific assertion failure line.
    * **Failure Card Rendering:** Transforms raw violation data into a structured **"Failure Card"**.
    * **Result Persistence:** Maintains the `AssertionRecord` history.
    * **Multi-Channel Export:**
        * **Console:** ANSI-colored dashboard with filtered traces and deep links.
        * **Platform Listener:** Notifies JUnit Platform or Gradle via `EngineExecutionListener`.

* **Primary Aggregate:** `TestRun` (Conceptual Session)
* **Ubiquitous Language:**
    * `AssertionRecord` (Status: PASSED/FAILED/ERROR)
    * `Failure Card`, `Blame Assignment`
    * **`Smart Filter`**, **`Trace Cleaning`**
    * `ReportingConfiguration`
* **Interactions:** Consumes `TestResult` from Execution and publishes the final report.