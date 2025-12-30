# DDD: Bounded Contexts in Kontrakt v3.0

The **Kontrakt** framework is architecturally divided into the following Bounded Contexts. These boundaries reflect the separation between **Static Analysis** (Discovery), **Dynamic Simulation** (Execution), and **Data-Rich Diagnosis** (Reporting).

## 1. Discovery & Planning Context
*(Package: `discovery`)*

This context is responsible for "Preparing the Mission." It analyzes the codebase to determine *what* to test and *how*, driven by the standalone Launcher.

* **Core Responsibilities:**
    * **Launcher Entry Point:** The `Launcher` receives arguments (CLI/Gradle) and triggers the discovery process, replacing the JUnit Platform.
    * **Scoped Scanning:** Scans the target scope (`All`, `Packages`, `Classes`) using `ClassGraph` to locate candidates.
    * **Strategy Selection:** Dynamically assigns a `ComplianceStrategy` to each candidate:
        * **`InterfaceContractStrategy`**: For **Automated Contract Verification** of interfaces (ensuring implementation compliance).
        * `ClassDataContractStrategy`: For state testing of data classes.
    * **Dependency Mapping:** Analyzes constructors to build a `DependencyMetadata` graph, deciding whether dependencies should be Mocked, Faked, or Real.
    * **Blueprint Creation:** Produces immutable `TestSpecification` aggregates that serve as instructions for the Execution Context.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `Launcher`, `ScanScope`, `ClasspathScanner`
    * `ComplianceStrategy`, `Contract`, `DataContract`
    * `TestSpecification`, `DiscoveredTestTarget`
* **Interactions:** Produces `TestSpecifications` consumed by the Execution Context.

---

## 2. Execution Context (The Generative Simulation Engine)
*(Package: `execution`)*

This context is the heart of the framework. It operates as a **Generative Simulation Engine** that combines automatic fixture generation with isolated execution environments.

* **Core Responsibilities:**
    * **Automated Fixture Generation:** A powerful sub-system (`FixtureGenerator`) that creates complex object graphs automatically (Recursive, Constraint-based).
    * **Ephemeral Lifecycle Management:** Creates a strictly isolated `EphemeralContext` for each run. **It ensures immediate destruction** of the context after execution to support high-throughput testing.
    * **Micro-DI Assembly:** The `TestInstanceFactory` acts as an internal assembler, building the Target and its generated dependencies on the fly.

    > ### 🛡️ **CORE LOGIC: Contract & Compliance Validation**
    > This is the defining responsibility where the "Kontrakt" is strictly enforced. It is not just about running code, but about **verifying invariants**.
    > * **Static Integrity (`ConfigurationValidator`):**
    >     * Ensures annotations and specifications are logically consistent before any execution begins.
    > * **Dynamic Behavior (`ContractValidator`):**
    >     * **Runtime Verification:** Intercepts method calls and state changes to verify they adhere to the assigned `ComplianceStrategy`.
    >     * **Invariant Checks:** Validates that `Purity`, `Idempotency`, and `State Constraints` are maintained throughout the lifecycle.
    >     * **Output:** Generates the raw pass/fail data that forms the basis of the final report.

    * **Event Emission:** Instead of holding results, it immediately converts execution data into lightweight `TestResultEvent` DTOs and publishes them to the Reporting Context.

* **Primary Aggregate:** `TestExecution` (Process-oriented)
* **Ubiquitous Language:**
    * `EphemeralContext`, `TestInstanceFactory`
    * `FixtureGenerator`, `GenerationRequest`, `RecursiveGenerator`
    * **`ContractValidator`**, **`ComplianceCheck`**, **`Invariant`**
    * `Scenario Control`
* **Interactions:** Consumes `TestSpecifications` and **emits** events to the Reporting Context via channels.

---

## 3. Reporting Context (Diagnosis & Export)
*(Package: `reporting`)* **[Major Update]**

This context is responsible for **Analysis, Filtering, and Exporting**. It decouples the heavy object graph from the results and provides a customizable view for the user.

* **Core Responsibilities:**
    * **Async Event Consumption:** Listens to the high-speed event channel from the Execution Context.
    * **Session Aggregation:** Maintains the `TestRun` aggregate, collecting all `AssertionRecords` to calculate final statistics (Total, Failed, Time).
    * **Code Synthesis (Snapshotting):** Reconstructs the executed method and parameters into a copy-pasteable **Synthetic Snapshot** string for debugging.
    * **Policy-Based Filtering:** Applies the `ReportingConfiguration` (e.g., "FAILURES_ONLY") to separate what is *stored* from what is *shown* (View vs Storage).
    * **Multi-Channel Export:** Adapts the final output to various formats:
        * **Console:** ANSI-colored, filtered text output.
        * **File:** Full XML/JSON dump for CI/CD integration.
        * **IDE:** Real-time UI updates (e.g., TeamCity messages).

* **Primary Aggregate:** `TestRun`
* **Ubiquitous Language:**
    * `TestRun`, `ReportingConfiguration`
    * `AssertionRecord` (with Seed & Snapshot)
    * `Synthetic Snapshot`, `TestResultEvent`
    * `View vs Storage`
* **Interactions:** Consumes events from Execution and publishes the final report to external I/O (Console, File).