# DDD: Aggregates and Services

This document provides a detailed blueprint of the core tactical patterns used within the `Kontrakt` framework. It serves as the single source of truth for the composition, responsibilities, and consistency rules of our domain's Aggregates and Domain Services.

---

## Aggregates in Kontrakt

Aggregates are clusters of domain objects that are treated as a single unit. They are responsible for enforcing consistency rules (invariants) via the Aggregate Root.

### The `TestSpecification` Aggregate
- **Context:** `Discovery & Planning Context`

- **Aggregate Root:** `TestSpecification`

- **Responsibility:** To represent the complete, immutable "plan" or "blueprint" for testing a single `Test Target`.

- **Core Behaviors (Methods):**
  - `getTarget(): DiscoveredTestTarget`: Returns the target that is planned to be tested.

  - `getDependencies(): List<DependencyMetadata>`: Returns the list of dependencies required by the target.

- **Invariants (Consistency Rules):**
  - A `TestSpecification` must always refer to exactly one `Test Target`.

  - Once created, a `TestSpecification` is immutable.

- **Composition:**

  - `DiscoveredTestTarget` (Value Object)

  - A list of `DependencyMetadata` (Value Objects)

### The `TestExecution` Aggregate
- **Context:** `Execution Context`

- **Aggregate Root:** `TestExecution`

- **Collaborators (Services Used):**
  - `MockingEngine`: To create mock objects for the `TestContext`.

  - `TestScenarioExecutor`: An interface representing a testing strategy. The `TestExecution` aggregate will select and delegate to the appropriate
 implementation of this interface.

- **Core Behaviors (Methods):**
  - `execute()`: Prepares the `TestContext`, selects the correct `TestScenarioExecutor` strategy, delegates scenario execution to it, and then records the final `TestResult`.

  - `getResult(): TestResult`: Returns the final, immutable `TestResult` after the execution is complete.

- **Responsibility:** To manage the stateful, live process of a single test run for one `Test Target`.

- **Invariants (Consistency Rules):**
  - A test can only be executed once.

  - The `TestResult` is recorded only upon completion.
- **Composition:**
  - `TestContext` (Entity)

  - `TestResult` (Value Object)

  - A list of `AssertionRecord` (Value Objects)

### The `TestRunReport` Aggregate
- **Context:** `Reporting Context`

- **Aggregate Root:** `TestRunReport`

- **Responsibility:** To collect all `TestResult`s and provide a final summary of the entire `Test Run`.

- **Core Behaviors (Methods):**
  - `addResult(result: TestResult)`: Adds a single `TestResult` to the report's collection.

  - `getSummary(): RunSummary`: Calculates and returns a summary of the entire test run.
- **Invariants (Consistency Rules):**
  - The list of `TestResult`s is append-only.

  - The `RunSummary` must always be consistent with the collected `TestResult`s.
- **Composition:**
  - A collection of all `TestResult`s (Value Objects)

  - `RunSummary` (Value Object)

---

## Domain Services in Kontrakt

Domain Services are stateless operations that encapsulate domain logic that doesn't naturally belong to a single Aggregate.

### `TestDiscoverer`
- **Context:** `Discovery & Planning Context`

- **Responsibility:** A stateless service that performs the `Classpath Scan`. It acts as a factory to create `TestSpecification` aggregates, linking them to any user-defined test classes found.

### `MockingEngine`
- **Context:** `Execution Context`

- **Responsibility:** A stateless service that abstracts away the specific mocking library (e.g., Mockito, MockK). It is used by the `TestContext`.

### `TestScenarioExecutor` (Strategy Interface)
- **Context:** `Execution Context`

- **Responsibility:** Defines the contract for a 'testing strategy' that executes scenarios and returns a list of `AssertionRecord`s. `Kontrakt` will provide multiple implementations of this interface.

- **Implementations:**
  - **`GeneratedScenarioExecutor`**: Implements the strategies for **Pillar 1 (Boundary Testing)** and **Pillar 3 (VO Contract Testing)**. It automatically generates test cases based on annotations.

  - **`UserDefinedScenarioExecutor`**: Implements the strategy for **Pillar 2 (Assisted Behavior Testing)**. It finds and executes test methods written by the user in a `@KontraktFor` class.

### `ReportGenerator`
- **Context:** `Reporting Context`

- **Responsibility:** A stateless service that takes the final `TestRunReport` aggregate and formats it into a human-readable output (e.g., for the console).