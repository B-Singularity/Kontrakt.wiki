### 1. Discovery Phase Events

*(This phase finds what to test.)*

1.  `TestRunTriggered`
    - A user or a tool initiates the test run.

2.  `DiscoveryStarted`
    - The framework begins scanning for test targets.

3.  `ContractInterfaceFound`
    - An interface marked with a `Kontrakt` annotation is discovered.

4.  `ImplementationFound`
    - A class that implements a discovered contract interface is found.

5.  `DiscoveryFinished`
    - The scanning process is complete, and a list of all tests to be executed has been compiled.

---

### 2. Execution Phase Events (per Test)

*(This phase runs for each implementation class found in the discovery phase.)*

6.  `TestExecutionStarted`
    - The execution of tests for a specific implementation class (e.g., `Car`) begins.

7.  `DependenciesAnalyzed`
    - The constructor of the implementation class is analyzed to identify its dependencies.

8.  `MocksCreated`
    - Mock objects are generated for the identified dependencies.

9.  `TestInstanceCreated`
    - The implementation class is instantiated with its dependencies (mocks) injected.

10. `TestMethodExecuted`
    - A specific method on the instance is called as part of a test scenario.

11. `AssertionEvaluated`
    - The outcome of the method execution is evaluated against a contract (assertion passes or fails).

12. `TestExecutionFinished`
    - All test scenarios for the specific implementation class are complete, and a `TestResult` is recorded.

---

### 3. Reporting Phase Events

*(This phase begins after all test executions are finished.)*

13. `ReportingStarted`
    - The framework begins to aggregate all `TestResult`s.

14. `ReportGenerated`
    - A user-facing summary of all test outcomes is created.

15. `TestRunCompleted`
    - The entire `Kontrakt` process is finished.