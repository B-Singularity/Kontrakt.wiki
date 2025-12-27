# DDD: Aggregates and Services (v2.1)

This document maps the core tactical patterns implementation within the **Kontrakt** framework. It serves as the source of truth for the responsibilities and consistency rules of our domain's Aggregates and Domain Services.

## Aggregates in Kontrakt

Aggregates are clusters of domain objects treated as a single unit, ensuring consistency through the Aggregate Root.

### 1. The `TestSpecification` Aggregate
*(Package: `discovery.domain.aggregate`)*

* **Context:** Discovery & Planning
* **Aggregate Root:** `TestSpecification`
* **Responsibility:** Represents the immutable "Blueprint" for testing a single **Test Target**. It binds the target class to a specific **Test Mode** and defines the dependency graph required for instantiation.
* **Composition:**
    * `DiscoveredTestTarget` (Value Object): Metadata about the SUT (System Under Test).
    * `DependencyMetadata` (Value Object): Defines strategy (`Real`, `Mock`, `Fake`) per constructor parameter.
    * `TestMode` (Value Object): `ContractAuto` (Interface testing) or `UserScenario`.
* **Invariants:**
    * A specification must have at least one valid `TestMode`.
    * All constructor dependencies must be resolved to a specific strategy.

### 2. The `TestExecution` Aggregate
*(Package: `execution.domain.aggregate`)*

* **Context:** Execution
* **Aggregate Root:** `TestExecution`
* **Responsibility:** Orchestrates the **Dynamic Lifecycle** of a test run. It manages the state transition from initialization -> execution -> result calculation, ensuring complete isolation.
* **Collaborators (Services):**
    * **`TestInstanceFactory`:** To assemble the object graph.
    * **`TestScenarioExecutor`:** To run the logic.
* **Core Behaviors:**
    * `execute()`:
        1.  Validates state (Atomic check to prevent re-execution).
        2.  Creates an **EphemeralTestContext** via the Factory.
        3.  Delegates logic to `TestScenarioExecutor`.
        4.  Compiles `AssertionRecord`s into a `TestResult`.
        5.  **Discards** the context (Scope termination).
* **Invariants:**
    * An execution instance is single-use (cannot be re-run).
    * Exceptions during execution must be captured as `ExecutionError`, not crashed.

---

## Domain Services in Kontrakt

Stateless services that encapsulate domain logic involving multiple aggregates or complex algorithms.

### 1. Discovery Services

* **`TestDiscoverer`**
    * **Responsibility:** Coordinates the classpath scanning and specification creation. It uses the `ClasspathScanner` (Adapter) to find candidates and applies `ComplianceStrategy` to filter them.

* **`ComplianceStrategy` (Policy)**
    * **Implementations:** `InterfaceContractStrategy`, `ClassDataContractStrategy`
    * **Responsibility:** Determines **if** a class is testable and **how** it should be tested. It acts as the "Gatekeeper" of the framework.

### 2. Execution Services (The Engine)

* **`TestInstanceFactory` (The Assembler)**
    * **Responsibility:** Acts as a **Micro-DI Container**.
    * **Logic:**
        * Recursively resolves constructor parameters.
        * **Circular Dependency Detection:** Tracks the `dependencyPath` to prevent StackOverflow.
        * Delegates generation to `FixtureGenerator` or `MockingEngine`.

* **`FixtureGenerator` (The Generator)**
    * **Responsibility:** The brain of the **Generative Testing** system. It coordinates various `TypeGenerator`s to produce random but valid data.
    * **Key Logic:**
        * **Recursive Control:** Uses `GenerationContext` to manage recursion depth.
        * **Delegation:** Routes requests to `ObjectGenerator`, `CollectionTypeGenerator`, `NumericTypeGenerator`, etc.

* **`ConstructorComplianceExecutor` (The Defender)**
    * **Responsibility:** Executes specialized scenarios for `@DataContract`.
    * **Logic:**
        * **Sanity Check:** Can I create the object with valid data?
        * **Defense Check:** Does the constructor throw exceptions when I inject invalid data (e.g., `null` for non-nullables)?

* **`Validator` Services**
    * **`ContractConfigurationValidator` (Static):** Performs "Pre-flight checks" on annotations (e.g., ensuring `@Min < @Max`).
    * **`ContractValidator` (Dynamic):** Verifies that runtime values satisfy the constraints defined in `@Contract`.

* **`TestScenarioExecutor` (The Runner)**
    * **Responsibility:** Executes the actual test logic against the prepared `EphemeralTestContext`.
    * **Logic:** Freezes the `Clock` to ensure deterministic execution of time-sensitive tests.

### 3. Reporting Services

* **`TestResult` (Output Artifact)**
    * **Responsibility:** While technically a Value Object, it acts as the carrier of the final verdict.
    * **Composition:** Contains the `Target`, `TestStatus` (`Passed`, `AssertionFailed`, `ExecutionError`), and a detailed list of `AssertionRecord`s.