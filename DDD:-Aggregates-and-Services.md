# DDD: Aggregates and Services (v2.0)

This document provides a detailed blueprint of the core tactical patterns used within the **Kontrakt** framework. It serves as the single source of truth for the composition, responsibilities, and consistency rules of our domain's Aggregates and Domain Services.

## Aggregates in Kontrakt

Aggregates are clusters of domain objects that are treated as a single unit. They are responsible for enforcing consistency rules (invariants) via the Aggregate Root.

### 1. The `TestSpecification` Aggregate

* **Context:** Discovery & Planning Context
* **Aggregate Root:** `TestSpecification`
* **Responsibility:** To represent the complete, immutable "plan" or "blueprint" for testing a single **Test Target**. It acts as the bridge between the abstract Contract and the concrete Implementation.
* **Core Behaviors (Methods):**
    * `getTargetClass()`: Returns the concrete implementation class (e.g., `RecruitServiceImpl`) to be instantiated.
    * `getContractInterface()`: Returns the interface defining the constraints (e.g., `RecruitService`).
    * `getDependencyPlan()`: Returns a prioritized list of dependencies and their resolved strategies (e.g., "UserRepo -> StatefulFake", "Clock -> Frozen").
* **Invariants:**
    * A `TestSpecification` must map exactly one Contract to exactly one Implementation.
    * All constructor parameters of the target must have a resolved mocking strategy.
* **Composition:**
    * `TargetMetadata` (Value Object)
    * List of `DependencyStrategy` (Value Objects)

### 2. The `TestExecution` Aggregate

* **Context:** Execution Context
* **Aggregate Root:** `TestExecution`
* **Responsibility:** To manage the **Ephemeral Lifecycle** of a simulation. It orchestrates the creation, execution, and immediate destruction of the test environment to prevent state leaking.
* **Collaborators (Services Used):**
    * **`TestInstanceFactory`:** To perform Micro-DI and assemble the target instance.
    * **`SmartMockEngine`:** To generate Semantic Fakes or Stateless Mocks.
    * **`ContextCleaner`:** To forcibly reset global states (ThreadLocal/Static) after execution.
* **Core Behaviors (Methods):**
    * `simulate(scenario)`:
        1.  Creates a fresh **EphemeralContext**.
        2.  Delegates to `TestInstanceFactory` to wire the object graph.
        3.  Executes the scenario logic.
        4.  Records the `TestResult`.
        5.  **Discards** the Context and triggers `ContextCleaner`.
    * `getResult()`: Returns the immutable result.
* **Invariants:**
    * Each execution must occur in a completely new memory scope (Heap Isolation).
    * No reference to the Target or Dependencies shall be retained after `simulate()` completes.
* **Composition:**
    * `EphemeralContext` (Entity - The disposable container)
    * `TestResult` (Value Object)
    * `CallLog` (Value Object - For verification)

### 3. The `TestRunReport` Aggregate

* **Context:** Reporting Context
* **Aggregate Root:** `TestRunReport`
* **Responsibility:** To collect all `TestResults` and provide a final summary, analyzing **Contract Violations**.
* **Core Behaviors (Methods):**
    * `addResult(result)`: Adds a result.
    * `analyzeViolations()`: Aggregates common failure patterns (e.g., "The 'IntRange' constraint was violated in 5 scenarios").
* **Composition:**
    * List of `TestResult`
    * `RunSummary` (Value Object)

---

## Domain Services in Kontrakt

Domain Services are stateless operations that encapsulate domain logic that doesn't naturally belong to a single Aggregate.

### 1. Discovery Services

* **`TestDiscoverer`**
    * **Responsibility:** Scans the classpath to find interfaces marked with `@Contract`.
* **`ImplementationFinder` (New)**
    * **Responsibility:** A heuristic service that locates the concrete implementation for a given interface. It applies rules like "Name matching (`*Impl`)" or "Single Implementation detection" to pair Contracts with Targets.

### 2. Execution Services

* **`TestInstanceFactory` (New / Core Engine)**
    * **Responsibility:** The **Micro-DI Assembler**. It analyzes the constructor of a Target Class, requests the appropriate Fakes/Mocks from the `SmartMockEngine`, and instantiates the Target. It replaces the need for Spring's ApplicationContext.

* **`SmartMockEngine` (Renamed)**
    * **Responsibility:** A decision-making engine for Test Doubles.
    * **Strategies:**
        * *Semantic Strategy:* Creates `StatefulFake` (Map-backed) for Repositories.
        * *Generative Strategy:* Creates `StatelessMock` (PBT-backed) for general services based on `@Contract` constraints.

* **`ContextCleaner` (New)**
    * **Responsibility:** A cleanup service that resets aggressive global states that GC cannot handle, such as `SecurityContextHolder`, `MDC`, or Static Mocks.

* **`TestScenarioExecutor` (Strategy Interface)**
    * **Implementations:**
        * **`ImplicitScenarioExecutor`:** Generates and runs PBT inputs based on interface constraints (No user code).
        * **`ExplicitSpecExecutor`:** Executes user-defined methods in a `.kt` Spec file, injecting the auto-wired components.

### 3. Reporting Services

* **`ReportGenerator`**
    * **Responsibility:** Formats the `TestRunReport` into human-readable outputs (Console, HTML, JUnit XML).