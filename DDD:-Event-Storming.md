# DDD: Event Storming (Event Sequence) v2.0

This document maps the domain events that occur within the **Kontrakt** framework. It reflects the updated architecture, focusing on the **Simulation Engine** and **Ephemeral Contexts**.

## 1. Discovery Phase Events
*(This phase finds what to test and maps interfaces to implementations.)*

1.  `TestRunTriggered`
    * The initial event when a user or tool initiates a test run (e.g., via CLI or IDE plugin).

2.  `DiscoveryStarted`
    * Signals that the `TestDiscoverer` has begun scanning the classpath.

3.  `ContractInterfaceFound`
    * An interface marked with a `@Contract` annotation is discovered.

4.  `ImplementationResolved`
    * **[New]** The framework has successfully located the concrete class (Implementation) that corresponds to the found Contract Interface (e.g., finding `RecruitServiceImpl` for `RecruitService`).

5.  `TestPlanCreated`
    * A `TestSpecification` (Blueprint) has been generated. This plan includes the target class, the list of dependencies required for its constructor, and the strategy to be used (Stateful vs. Stateless).

6.  `DiscoveryFinished`
    * Signals that the scanning process is complete and the list of all test plans is finalized.

---

## 2. Execution Phase Events (per Test Target)
*(This phase creates the simulation. Events differ based on the execution strategy.)*

### Common Lifecycle: The Ephemeral Context
*(All strategies share this setup/teardown sequence.)*

1.  `ScenarioStarted`
    * A specific test case (either auto-generated or user-defined) has begun execution.

2.  `EphemeralContextCreated`
    * **[New]** A brand new, isolated `TestContext` is initialized in the heap memory.

3.  `TimeFrozen`
    * **[New]** The global `Clock` provider is fixed to a deterministic time (e.g., start of execution).

4.  `MicroDIWiringStarted`
    * **[New]** The `TestInstanceFactory` begins analyzing the constructor of the Target Class to resolve dependencies.

5.  `SemanticMockDecided`
    * **[New]** The framework decides the role of a dependency based on annotations or naming conventions.
    * *Branch A:* `StatefulFakeBound` - A dependency is identified as a Repository/Store. An in-memory Map-based implementation is created.
    * *Branch B:* `StatelessMockBound` - A dependency is identified as a Service/Component. A generative proxy based on PBT constraints is created.

6.  `TargetInstantiated`
    * The Target Class is created using the prepared Fakes and Mocks via constructor injection.

### Strategy A: Automated Constraint Verification (Implicit Mode)
*(Used for general interfaces with `@IntRange`, `@Pattern`, etc.)*

7.  `ConstraintAnalyzed`
    * The framework parses annotations on the method parameters.

8.  `PbtInputsGenerated`
    * The `FixtureGenerator` creates random or boundary values (e.g., `0`, `-1`, `MAX_INT`) satisfying the contract.

9.  `MethodInvoked`
    * The target method is called with the generated inputs.

10. `ContractVerified` / `ContractViolated`
    * The return value is checked against the contract constraints, or an unexpected exception is caught.

### Strategy B: Explicit Spec Execution (Explicit Mode)
*(Used when a user writes a `.kt` Spec file with Assertions.)*

7.  `SpecMethodFound`
    * A user-defined method inside a `@KontraktSpec` class is identified.

8.  `SpecMethodInvoked`
    * The user's method is called, injecting the pre-wired Target and Dependencies as parameters.

9.  `InteractionVerified`
    * **[New]** (Optional) The framework automatically verifies if the Target interacted with the injected Spies/Fakes (e.g., "Did the Service call the Repository?").

10. `UserAssertionEvaluated`
    * An explicit `assert` statement written by the developer is executed.

### Common Teardown
*(Occurs immediately after any strategy finishes.)*

11. `GlobalStateCleaned`
    * **[New]** The `ContextCleaner` forcibly resets `ThreadLocal` variables (e.g., `SecurityContext`) and Static mocks.

12. `ContextDiscarded`
    * **[New]** The `TestContext` reference is dropped, making the entire object graph eligible for Garbage Collection. **No state is preserved.**

---

## 3. Reporting Phase Events
*(Aggregates results and identifies contract violations.)*

1.  `ReportingStarted`
    * Signals the start of result processing.

2.  `TestResultAggregated`
    * A `TestResult` containing the status, duration, and any `ContractViolation` details is collected.

3.  `CoverageCalculated`
    * (Optional) The framework calculates how many constraints defined in the Interface were actually exercised.

4.  `ReportGenerated`
    * The final output is rendered.

5.  `TestRunCompleted`
    * The process terminates.