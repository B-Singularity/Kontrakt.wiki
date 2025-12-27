# DDD: Bounded Contexts in Kontrakt v2.1

The **Kontrakt** framework is architecturally divided into the following Bounded Contexts. These boundaries reflect the separation between static analysis, dynamic simulation, and result aggregation.

## 1. Discovery & Planning Context
*(Package: `discovery`)*

This context is responsible for analyzing the static structure of the codebase to determine *what* is testable and *how* to test it using specific strategies.

* **Core Responsibilities:**
    * **Scoped Scanning:** Scans the target scope (`All`, `Packages`, `Classes`) using `ClassGraph` to locate candidates.
    * **Strategy Selection:** Dynamically assigns a `ComplianceStrategy` to each candidate:
        * `InterfaceContractStrategy`: For behavioral testing of interfaces.
        * `ClassDataContractStrategy`: For state testing of data classes.
    * **Dependency Mapping:** Analyzes constructors to build a `DependencyMetadata` graph, deciding whether dependencies should be Mocked (Stateless), Faked (Stateful), or Real (Environment).
    * **Blueprint Creation:** Produces immutable `TestSpecification` aggregates that serve as instructions for the Execution Context.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `ScanScope`, `ClasspathScanner`
    * `ComplianceStrategy`, `Contract`, `DataContract`
    * `TestSpecification`, `DiscoveredTestTarget`
* **Interactions:** Produces `TestSpecifications` consumed by the Execution Context.

---

## 2. Execution Context (The Generative Simulation Engine)
*(Package: `execution`)*

This context is the heart of the framework. It operates as a **Generative Simulation Engine** that combines automatic fixture generation with isolated execution environments.

* **Core Responsibilities:**
    * **Automated Fixture Generation:** A powerful sub-system (`FixtureGenerator`) that creates complex object graphs automatically.
        * **Recursive Generation:** Handles nested objects and prevents infinite loops via `GenerationContext`.
        * **Constraint Satisfaction:** Generates random values that satisfy annotations (`@Pattern`, `@Size`, `@IntRange`).
        * **Polymorphic Resolution:** Automatically selects concrete subtypes for `Sealed Classes`.
    * **Ephemeral Lifecycle Management:** Creates a strictly isolated `EphemeralTestContext` for each run, ensuring a "clean slate" (Heap Isolation) for every scenario.
    * **Micro-DI Assembly:** The `TestInstanceFactory` acts as an on-the-fly Dependency Injection container, assembling the Target and its generated dependencies.
    * **Compliance Validation:**
        * **Static:** `ContractConfigurationValidator` ensures annotations are logically consistent.
        * **Dynamic:** `ConstructorComplianceExecutor` and `ContractValidator` verify runtime behavior and state integrity.

* **Primary Aggregate:** `TestExecution`
* **Ubiquitous Language:**
    * `EphemeralTestContext`, `TestInstanceFactory`
    * `FixtureGenerator`, `GenerationRequest`, `RecursiveGenerator`
    * `ValidationRule`, `ConstructorCompliance`
    * `AssertionRecord`
* **Interactions:** Consumes `TestSpecifications` and produces detailed `AssertionRecord` lists.

---

## 3. Reporting Context
*(Package: `execution.domain.vo` & `adapter.junit`)*

This context is responsible for aggregating the granular assertions from the simulation and translating them into a standardized verdict.

* **Core Responsibilities:**
    * **Result Aggregation:** Collects `AssertionRecord` objects from the execution phase.
    * **Verdict determination:** Applies logic to determine the final `TestStatus`:
        * **Passed:** All assertions passed.
        * **AssertionFailed:** A logical breach of the contract (Expected vs Actual).
        * **ExecutionError:** An unexpected runtime crash (e.g., Generation failure).
    * **JUnit Integration:** Maps the internal `TestResult` domain object to the JUnit Platform's `TestExecutionResult`, allowing integration with IDEs and CI/CD tools.

* **Primary Aggregate:** `TestResult`
* **Ubiquitous Language:**
    * `TestResult`, `TestStatus`
    * `AssertionRecord` (Expected, Actual, Message)
    * `ExecutionError`, `ContractViolation`
* **Interactions:** Consumes the output of `TestExecution` and publishes the final report to the external world.