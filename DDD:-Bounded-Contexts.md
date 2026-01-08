# DDD: Bounded Contexts in Kontrakt (v3.3)

**Updated for ADR-020: Added Stack Trace Filtering Strategy**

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
    * **Distinguished Failure Handling:**
        * **User Configuration Guard:** Detects logical errors and flags them as **`Setup Failed (User)`**.
        * **System Integrity Check:** Catches unexpected runtime crashes and flags them as **`Internal Error (Framework)`**.

    ### ⚡ Phase 2: Intercepted Execution Pipeline
    * **Interceptor Topology (`RealInterceptorChain`):** Manages a flat list of interceptors to handle cross-cutting concerns.
    * **Centralized Result Resolution (`ResultResolverInterceptor`):**
        * **The Brain:** Catches all unhandled exceptions.
        * **Coordinate Mining:** Analyzes stack traces to identify the exact **File:Line**.
        * **Lazy Success:** Optimizes performance by skipping detailed metadata for successful tests unless needed.
    * **Pure Execution (`DefaultScenarioExecutor`):** The terminal component that performs the actual `method.invoke()`.

    ### 🛡️ Contract & Compliance Validation
    * **Dynamic Behavior (`ContractValidator`):** Verifies runtime values against `ContractClauses`.
    * **Attribution:** Identifies the specific **Responsibility** (Class, Method, Parameter) when a violation occurs.

* **Primary Aggregate:** `TestExecution`
* **Ubiquitous Language:**
    * **Phase 1 (Setup)**, **Phase 2 (Execution)**
    * **`User Setup Failure`** vs **`Framework Internal Error`**
    * `TestInstanceFactory`, `FixtureGenerator`
    * `Interceptor Chain`, `ResultResolver`, `Coordinate Mining`
    * `EphemeralContext`, `ScenarioExecutor`
* **Interactions:** Emits lightweight `TestResultEvent` DTOs to the Reporting Context via channels.

---

## 3. Reporting Context (Diagnosis & Export)
*(Package: `reporting`)*

This context is responsible for **Analysis, Filtering, and Exporting**. It acts as the "Lens" through which the user sees the execution, ensuring clarity by hiding framework complexity.

* **Core Responsibilities:**
    * **Async Event Consumption:** Listens to the high-speed event channel from the Execution Context.
    * **Session Aggregation:** Maintains the `TestRun` aggregate, collecting all `AssertionRecords`.
    * **Smart Stack Trace Filtering:** **[New Core Logic]**
        * **Noise Reduction:** Automatically strips internal framework frames (e.g., `execution.interceptor.*`, `kotlin.reflect.*`, `sun.reflect.*`) from the stack trace.
        * **Focus:** Ensures the top-most visible frame is always the user's test code or the specific assertion failure line.
    * **Blame Assignment Strategy:** Determines how to present the failure based on its type (User Fault vs Framework Fault).
    * **Failure Card Rendering:** Transforms raw violation data into a structured **"Failure Card"**.
    * **Code Synthesis (Snapshotting):** Reconstructs the executed method and parameters into a copy-pasteable **Synthetic Snapshot**.
    * **Multi-Channel Export:**
        * **Console:** ANSI-colored dashboard with filtered traces and deep links.
        * **File (Archive/View):** JSON Schema and HTML Report.

* **Primary Aggregate:** `TestRun`
* **Ubiquitous Language:**
    * `TestRun`, `ReportingConfiguration`
    * `AssertionRecord`, `Failure Card`
    * **`Smart Filter`**, **`Trace Cleaning`**
    * `Blame Assignment`, `Internal Error Banner`
    * `Synthetic Snapshot`, `Error Code`
* **Interactions:** Consumes events from Execution and publishes the final report to external I/O.