# DDD: Event Storming (Event Sequence) v3.0
**Standalone Execution Ecosystem & Data-Rich Reporting**

This document maps the domain events for the **Kontrakt Standalone Framework**. It defines how the framework starts by itself, runs tests automatically, synthesizes executable code snippets, and filters reports based on user policy.

## 1. Discovery & Initialization Phase
*(This phase boots the framework, loads user settings, and finds what to test.)*

1.  **`KontraktLauncherInvoked`** **[Entry Point]**
    * **Description:** The framework is started by the CLI, Gradle Plugin, or IDE.
    * **Data:** Target classes to test, path to the configuration file.

2.  **`ReportingConfigurationLoaded`**
    * **Description:** The framework loads the user's preference for reporting (e.g., "Show only failures", "Enable code snapshot").
    * **Outcome:** A `ReportingConfiguration` object is ready to use.

3.  **`TestRunInitialized`**
    * **Description:** The framework creates a blank "Report Card" (`TestRun`) to track the entire session.
    * **Data:** Run ID, Start Time.

4.  **`ClasspathScanned`**
    * **Description:** The `TestDiscoverer` looks through the project files to find classes marked with `@KontraktTest` or `@Contract`.

5.  **`ComplianceStrategySelected`**
    * **Description:** The framework decides how to test each found class (e.g., "Check Data Structure" vs "Check Interface Behavior").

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

7.  **`ContractViolated` / `AssertionFailed`**
    * **Description:**
        * *Violation:* The business logic rule (Contract) was broken.
        * *Failure:* A simple value check failed.

8.  **`SnapshotSynthesized`** **[Core Feature]**
    * **Description:** If enabled by config, the framework reconstructs the executed method and parameters into a **copy-pasteable code string**.
    * **Purpose:** Allows the developer to see exactly what code was executed during the automatic test.

9.  **`AssertionRecorded`**
    * **Description:** The `AssertionRecord` (Status, Time, Seed, Snapshot) is saved to the main `TestRun`. (Everything is saved here regardless of filtering.)

### Teardown
10. **`ContextDiscarded`**
    * **Description:** The memory space used for this test is immediately discarded to free up resources.

---

## 3. Reporting & Export Phase
*(The framework processes the results and shows them to the user.)*

1.  **`ResultFiltered`**
    * **Description:** Before showing output, the framework checks the `ReportingConfiguration`.
    * **Logic:** If the policy is "FAILURES_ONLY" and the test passed, this event hides the output from the console (but keeps it in the file).

2.  **`RealTimeViewUpdated`**
    * **ConsoleAdapter:** Prints the filtered result text with colors.
    * **IDEAdapter:** Sends a special message to update the IDE's UI tree.

3.  **`TestRunFinished`**
    * **Description:** All test scenarios have been processed.

4.  **`ReportExported`**
    * **Console:** Prints a final summary (Total, Failed, Time).
    * **File:** Exports the full raw data to `TEST-kontrakt.xml` (for CI servers).
    * **Artifact:** Saves `kontrakt-result.json` (The complete data source).

5.  **`ProcessTerminated`**
    * **Description:** The Launcher exits with a status code (0 for Success, 1 for Failure) to signal the build tool.