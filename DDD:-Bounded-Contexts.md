# DDD: Bounded Contexts in Kontrakt (v3.2)

**Updated for ADR-019 & ADR-020**

The **Kontrakt** framework is architecturally divided into the following Bounded Contexts. These boundaries reflect the separation between **Static Analysis** (Discovery), **Two-Phase Simulation** (Execution), and **Data-Rich Diagnosis** (Reporting).

## 1. Discovery & Planning Context
*(Package: `discovery`)*

This context is responsible for "Preparing the Mission." It analyzes the codebase to determine *what* to test and *how*, driven by the standalone Launcher.

* **Core Responsibilities:**
    * **Launcher Entry Point:** The `Launcher` receives arguments (CLI/Gradle) and triggers the discovery process.
    * **Scoped Scanning:** Scans the target scope (`All`, `Packages`, `Classes`) using `ClassGraph` to locate candidates.
    * **Strategy Selection:** Dynamically assigns a `ComplianceStrategy` to each candidate:
        * **`InterfaceContractStrategy`**: For automated contract verification of interfaces.
        * **`ClassDataContractStrategy`**: For state testing of data classes.
    * **Clause Parsing:** Parses annotations into immutable **`ContractClause`** objects (The "Laws").
    * **Blueprint Creation:** Produces immutable `TestSpecification` aggregates.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `Launcher`, `ScanScope`, `ClasspathScanner`
    * `ComplianceStrategy`, `Contract`, `DataContract`
    * `ContractClause`, `TestSpecification`
* **Interactions:** Produces `TestSpecifications` consumed by the Execution Context.

---

## 2. Execution Context (The Generative Simulation Engine)
*(Package: `execution`)*

This context is the heart of the framework. It operates as a **Generative Simulation Engine** that splits the lifecycle into two distinct phases: **Setup (Assembly)** and **Execution (Interceptor Pipeline)**.

* **Core Responsibilities:**

    ### 🏭 Phase 1: Generative Assembly (Setup)
    * **Automated Fixture Generation:** A sub-system (`FixtureGenerator`) that creates complex object graphs automatically using a "Swallow & Retry" fallback strategy.
    * **Micro-DI Assembly (`TestInstanceFactory`):** Orchestrates the creation of the SUT (System Under Test).
    * **Fail-Fast Boundary:** If dependency resolution fails here, it is flagged as a **`Setup Failure`** (distinct from a test failure), preventing the test from running.

    ### ⚡ Phase 2: Intercepted Execution Pipeline
    * **Interceptor Topology (`RealInterceptorChain`):** Manages a flat list of interceptors to handle cross-cutting concerns (Auditing, Timeout, Error Handling) separately from business logic.
    * **Centralized Result Resolution (`ResultResolverInterceptor`):**
        * **The Brain:** Catches all unhandled exceptions from the pipeline.
        * **Coordinate Mining:** Analyzes stack traces to identify the exact **File:Line** of the error.
        * **Lazy Success:** Optimizes performance by calculating detailed metadata for successful tests only when `Trace Mode` is active.
    * **Pure Execution (`DefaultScenarioExecutor`):** The terminal component that performs the actual `method.invoke()`. It is stateless and does not handle exceptions.

    ### 🛡️ Contract & Compliance Validation
    * **Dynamic Behavior (`ContractValidator`):** Verifies runtime values against `ContractClauses`.
    * **Attribution:** Identifies the specific **Responsibility** (Class, Method, Parameter) when a violation occurs.

* **Primary Aggregate:** `TestExecution`
* **Ubiquitous Language:**
    * **Phase 1 (Setup)**, **Phase 2 (Execution)**
    * `TestInstanceFactory`, `FixtureGenerator`
    * **`Interceptor Chain`**, **`ResultResolver`**, **`Coordinate Mining`**
    * `EphemeralContext`, `ScenarioExecutor`
* **Interactions:** Emits lightweight `TestResultEvent` DTOs to the Reporting Context via channels.

---

## 3. Reporting Context (Diagnosis & Export)
*(Package: `reporting`)*

This context is responsible for **Analysis, Filtering, and Exporting**. It decouples the heavy object graph from the results and provides a customizable view for the user.

* **Core Responsibilities:**
    * **Async Event Consumption:** Listens to the high-speed event channel from the Execution Context.
    * **Session Aggregation:** Maintains the `TestRun` aggregate, collecting all `AssertionRecords`.
    * **Failure Card Rendering:** Transforms raw violation data into a structured **"Failure Card"** that visually separates the *Expected Behavior* from the *Actual Violation*.
    * **Code Synthesis (Snapshotting):** Reconstructs the executed method and parameters into a copy-pasteable **Synthetic Snapshot** string.
    * **Policy-Based Filtering:** Applies the `ReportingConfiguration` (e.g., "FAILURES_ONLY") to separate what is *stored* from what is *shown*.
    * **Multi-Channel Export:**
        * **Console:** ANSI-colored dashboard.
        * **File (Archive/View):** JSON Schema and HTML Report.

* **Primary Aggregate:** `TestRun`
* **Ubiquitous Language:**
    * `TestRun`, `ReportingConfiguration`
    * `AssertionRecord`, `Failure Card`
    * `Synthetic Snapshot`, `Error Code`
* **Interactions:** Consumes events from Execution and publishes the final report to external I/O.