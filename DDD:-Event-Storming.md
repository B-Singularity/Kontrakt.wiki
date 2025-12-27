# DDD: Event Storming (Event Sequence) v2.1
**Refining the Simulation Engine with Recursive Generation & Strategy Patterns**

This document maps the domain events within the **Kontrakt** framework. It builds upon the v2.0 philosophy of "Ephemeral Contexts" while incorporating the concrete implementation of the **Fixture Generator System** and **Compliance Strategies**.

## 1. Discovery Phase Events
*(This phase finds what to test and maps interfaces to implementations using Strategies.)*

1.  **`TestRunInitiated`**
    * The initial event when a user or tool initiates a test run via the JUnit Platform (`KontraktTestEngine`).

2.  **`ClasspathScanned`**
    * Signals that the `TestDiscoverer` has begun scanning the classpath (using ClassGraph).

3.  **`ComplianceStrategySelected`** **[Core Logic]**
    * The framework iterates through registered strategies to decide the testability of a class.
    * *Branch A:* `ClassDataContractStrategy` selects classes annotated with `@DataContract`.
    * *Branch B:* `InterfaceContractStrategy` selects interfaces annotated with `@Contract`.
    * *Branch C:* **Skip** (No matching strategy found).

4.  **`TestSpecificationRegistered`**
    * A `TestSpecification` (Blueprint) is created, binding the **Target Class** with its determined **Strategy**, and is registered to the `TestDescriptor` tree.

5.  **`DiscoveryFinished`**
    * Signals that the scanning process is complete and the execution plan is finalized.

---

## 2. Execution Phase Events (per Test Target)
*(This phase creates the simulation. Events follow the specific strategy selected in Phase 1.)*

### Common Lifecycle: The Ephemeral Context
*(All strategies share this setup/teardown sequence.)*

1.  **`ScenarioStarted`**
    * The JUnit Engine triggers the execution of a specific `TestDescriptor`.

2.  **`EphemeralContextCreated`**
    * A brand new, isolated `TestContext` is initialized in the heap memory to hold the Object Graph.

3.  **`ConfigurationValidated`** **[New]**
    * **Pre-flight Check:** `ContractConfigurationValidator` checks for logical errors in annotations (e.g., mutually exclusive rules like `@Positive` & `@Negative` on the same field).
    * *Outcome:* If invalid, the test fails immediately with `KontraktConfigurationException`.

4.  **`TimeFrozen`**
    * The global `Clock` provider is fixed to a deterministic instant (start of execution) to ensure `TimeTypeGenerator` produces consistent values.

5.  **`DependencyGraphTraversed`** **[New]**
    * The `TestInstanceFactory` begins analyzing the constructor of the Target Class.
    * **Recursion Control:** The `GenerationContext` tracks visited types. If a circular dependency is detected (e.g., A -> B -> A), a `RecursiveGenerationFailedException` is thrown to prevent StackOverflow.

6.  **`GeneratorSelected`**
    * The `FixtureGenerator` routes the dependency creation request to a specific implementation:
    * *Terminal:* `Numeric`, `String`, `Boolean`, `Time` generators.
    * *Recursive:* `Object` (for nested DTOs), `Collection`, `SealedType` generators.

7.  **`TargetInstantiated`**
    * The Target Class is created using the fully generated dependency graph and registered in the context.

### Strategy A: Data Contract Verification (Stateful)
*(Triggered for `@DataContract` classes to verify state integrity.)*

8.  **`ConstructorComplianceChecked`** **[New]**
    * The `ConstructorComplianceExecutor` performs a two-step validation:
    * *Step 1 (Sanity):* Injects **valid** generated data to ensure the instance is created successfully.
    * *Step 2 (Defense):* Intentionally injects **invalid** data (e.g., `null` for non-nullable, out-of-range values) to verify the constructor throws the expected exceptions.

9.  **`AssertionRecorded`**
    * The result of the compliance check is saved as an `AssertionRecord` (Status: `PASSED` or `FAILED`).

### Strategy B: Interface Contract Simulation (Behavioral)
*(Triggered for `@Contract` interfaces to verify behavioral constraints.)*

8.  **`ProxyIntercepted`**
    * Method calls to the interface are intercepted by the `MockingEngine` (Proxy).

9.  **`ConstraintValidated`**
    * The `ContractValidator` checks if the arguments provided to the method match the `@Contract` annotations (e.g., `@Min`, `@NotBlank`).

10. **`BehaviorSimulated`**
    * The framework executes the method logic (or delegates to a Mock/Spy).

11. **`AssertionRecorded`**
    * Any violation of the contract or unexpected exception is captured as an `AssertionRecord`.

### Common Teardown
*(Occurs immediately after any strategy finishes.)*

12. **`GlobalStateCleaned`**
    * The framework resets any `ThreadLocal` variables or static mocks.

13. **`ContextDiscarded`**
    * The `EphemeralTestContext` reference is dropped, making the entire object graph eligible for Garbage Collection. **No state is preserved.**

---

## 3. Reporting Phase Events
*(Aggregates results and identifies contract violations.)*

1.  **`ResultAggregated`**
    * The `TestExecution` service collects all `AssertionRecord` objects generated during the session.

2.  **`StatusDetermined`**
    * The framework derives the final `TestStatus`:
    * **`Passed`**: All records are `PASSED`.
    * **`AssertionFailed`**: At least one record is `FAILED` (contains Expected vs. Actual).
    * **`ExecutionError`**: A runtime exception (e.g., `GenerationFailedException`) occurred.

3.  **`ReportGenerated`**
    * A immutable `TestResult` value object is created.

4.  **`TestRunCompleted`**
    * The `KontraktTestEngine` notifies the JUnit Platform of the final outcome.