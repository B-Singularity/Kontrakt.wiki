# DDD: Event Storming (Event Sequence) v3.1
**Standalone Execution Ecosystem & Data-Rich Reporting**

This document maps the domain events for the **Kontrakt Standalone Framework**. It defines how the framework starts by itself, runs tests automatically, synthesizes executable code snippets, and filters reports based on user policy.

## 1. Discovery & Initialization Phase
*(This phase boots the framework, loads user settings, and finds what to test.)*

1.  **`KontraktLauncherInvoked`** **[Entry Point]**
    * **Description:** The framework is started by the CLI, Gradle Plugin, or IDE.
    * **Data:** Target classes to test, path to the configuration file.

2.  **`ReportingConfigurationLoaded`**
    * **Description:** The framework loads the user's preference for reporting (e.g., "Archive Mode", "Verbose Level").
    * **Outcome:** A `ReportingConfiguration` object is ready to use.

3.  **`TestRunInitialized`**
    * **Description:** The framework creates a blank "Report Card" (`TestRun`) to track the entire session.
    * **Data:** Run ID, Start Time.

4.  **`ClasspathScanned`**
    * **Description:** The `TestDiscoverer` looks through the project files to find classes marked with `@KontraktTest` or `@Contract`.

5.  **`ComplianceStrategySelected`**
    * **Description:** The framework decides how to test each found class and **parses annotations into `ContractClause` objects** (The "Laws").
    * **Outcome:** Strategies are assigned (e.g., `InterfaceContractStrategy`).

6.  **`ExecutionPlanFinalized`**
    * **Description:** A final list of `TestScenario`s is sorted and ready to run.

---

## 2. Execution Phase (The Simulation Loop)

### Context Setup
1.  **`ScenarioStarted`**
    * **Description:** The framework picks the next test case from the list.

2.  **`EphemeralContextCreated`**
    * **Description:** A clean, isolated memory space is allocated for this specific test to prevent side effects.

3.  **`ConfigurationValidated`**
    * **Description:** The framework checks annotations for logical errors (e.g., ensuring a number isn't required to be both positive and negative).

4.  **`DependencyTreeAnalyzed`** & **`FixtureGenerated`**
    * **Description:** The framework identifies what objects the test target needs and automatically generates them.

5.  **`TargetInstantiated`**
    * **Description:** The test target object is created using the generated parts.

### Verification & Snapshotting
6.  **`InteractionSimulated`**
    * **Description:** The framework executes the method or intercepts calls using a proxy.

7.  **`ContractViolated` / `AssertionFailed`** **[Updated]**
    * **Description:** A violation is detected. The framework captures:
        * **Attribution:** Who caused it? (Class, Method, **Parameter**).
        * **Error Code:** Assigns a machine-readable code (e.g., `CONTRACT.RANGE.MAX_EXCEEDED`).
        * **Values:** Captures `Input`, `Actual`, and `Expected` values.

8.  **`SnapshotSynthesized`** **[Core Feature]**
    * **Description:** If enabled by config, the framework reconstructs the executed method and parameters into a **copy-pasteable code string**.
    * **Purpose:** Allows the developer to see exactly what code was executed during the automatic test.

9.  **`AssertionRecorded`** **[Updated]**
    * **Description:** The `AssertionRecord` is saved. It now explicitly contains the **`ContractClause` object** (The Law) and the **`ViolationDetails`** (The Fact) separately.

### Teardown
10. **`ContextDiscarded`**
    * **Description:** The memory space used for this test is immediately discarded to free up resources.

---

## 3. Reporting & Export Phase
*(The framework processes the results and shows them to the user.)*

1.  **`ResultFiltered`**
    * **Description:** Before showing output, the framework checks the `ReportingConfiguration` (e.g., "FAILURES_ONLY").

2.  **`FailureCardRendered`** **[New Event]**
    * **Description:** For failed tests, the raw data is formatted into a structured **"Failure Card"**.
    * **Logic:**
        * Maps the `ContractClause` to a human-readable "Expected Behavior" section.
        * Highlights the **Responsibility (Attribution)**.
        * Embeds the **Error Code** and **Synthetic Snapshot**.

3.  **`RealTimeViewUpdated`**
    * **ConsoleAdapter:** Prints the **Failure Card** (with deep links to files) and updates the progress bar.
    * **IDEAdapter:** Sends a special message to update the IDE's UI tree.

4.  **`TestRunFinished`**
    * **Description:** All test scenarios have been processed.

5.  **`ReportExported`** **[Updated]**
    * **Console:** Prints a final summary (Total, Failed, Time) and a link to the HTML report.
    * **File (Archive):** Saves `kontrakt-result.json` containing the **Machine-Readable Schema** (for CI/CD statistics).
    * **File (View):** Generates `index.html` (SPA) for deep analysis.

6.  **`ProcessTerminated`**
    * **Description:** The Launcher exits with a status code (0 for Success, 1 for Failure) to signal the build tool.