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
### 1. Discovery Phase Events

*(This phase is common to all strategies and finds what to test.)*

1.  `TestRunTriggered`

    -   The initial event when a user or tool initiates a test run, starting the `Kontrakt` framework.
2.  `DiscoveryStarted`

    -   Signals that the `TestDiscoverer` has begun scanning the classpath.
3.  `ContractFound`

    -   Signifies that a class or interface marked with a Kontrakt annotation (e.g., `@Contract`) has been discovered during the scan.
4.  `TestPlanCreated`

    -   Signifies that the analysis of a single `Contract` is complete, and a `TestSpecification` ("blueprint") defining how to test it has been generated.
5.  `DiscoveryFinished`

    -   Signals that the scanning process is complete and the list of all test plans is finalized.

---

### 2. Execution Phase Events (per Test Target)

*(This phase's event sequence differs based on the test strategy.)*

#### Pillar 1: Fully Automated Boundary Testing (e.g., for `@IntRange`)

1.  `ExecutionStarted`

    -   The execution for a specific method with a boundary annotation (e.g., `setScore(score: Int)`) has begun.
2.  `BoundaryRuleDiscovered`

    -   A constraint annotation like `@IntRange(min=0, max=100)` was found, and the boundary values to test have been identified.
3.  `DependenciesAnalyzed`

    -   The constructor of the `Test Target` is analyzed to identify its dependencies.
4.  `MocksCreated`

    -   Mock objects for all required dependencies are generated.
5.  `TestInstanceCreated`

    -   The `Test Target` instance is created with its mocked dependencies injected.
6.  `BoundaryScenarioGenerated`

    -   A specific input value for the test (e.g., `-1`) has been generated based on the boundary rule.
7.  `MethodInvoked`

    -   The target method is called with the generated scenario value (e.g., `setScore(-1)`).
8.  `AssertionEvaluated` -> `AssertionPassed`

    -   The framework's internal assertion (e.g., "an exception must be thrown") has passed as expected.
9.  `TestExecutionFinished`

    -   All boundary scenarios for this method are complete.

#### Pillar 2: Assisted Behavior Testing (e.g., for `@KontraktFor`)

1.  `ExecutionStarted`

    -   The execution for a specific user-defined test class (e.g., `CalculatorKontraktTest`) has begun.
2.  `DependenciesAnalyzed`

    -   The constructor of the `Test Target` is analyzed to identify its dependencies.
3.  `MocksCreated`

    -   Mock objects for all required dependencies are generated.
4.  `TestInstanceCreated`

    -   The `Test Target` instance is created with its mocked dependencies injected.
5.  `UserTestMethodFound`

    -   The user-written test method marked with `@KontraktTest` has been found.
6.  `UserTestMethodInvoked`

    -   The user's test method is called, with the prepared `Test Target` instance injected as a parameter.
7.  `AssertionEvaluated`

    -   An assertion from within the user's test method (e.g., `assertEquals`) has been executed.
8.  `TestExecutionFinished`

    -   The user-defined test method has completed.

#### Pillar 3: Fully Automated Value Object Contract Testing (e.g., for `@ValueObjectContract`)

1.  `ExecutionStarted`

    -   The contract verification for a specific Value Object has begun.
2.  `DependenciesAnalyzed`

    -   The constructor of the VO is analyzed to identify its dependencies (if any).
3.  `MocksCreated`

    -   Mock objects for any dependencies required by the VO's constructor are generated.
4.  `EqualityTestGenerated`

    -   The scenario to verify the `equals()` contract has been prepared.
5.  `InstancesForEqualityCreated`

    -   Two identical instances of the VO are created, using mocked dependencies if required.
6.  `AssertionEvaluated`

    -   The `equals()` comparison between the two instances has been performed.
7.  ... (This repeats for all standard VO contract checks like `hashCode()` and constructor validation) ...
8.  `TestExecutionFinished`

    -   All standard contract verifications for this VO are complete.

### 3. Reporting Phase Events

*(This phase is common to all strategies and aggregates the results.)*

1.  `ReportingStarted`

    -   Signals the start of the final report generation after all tests have been executed.
2.  `TestResultAggregated`

    -   A single `TestResult` object from an execution phase has been received for aggregation. (This event occurs for each test).
3.  `ReportGenerated`

    -   The final, user-facing report (e.g., console output) has been created from all aggregated results.
4.  `TestRunCompleted`

    -   The final event, signaling that the entire `Kontrakt` process has finished successfully.