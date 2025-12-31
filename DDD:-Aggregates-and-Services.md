# DDD: Aggregates and Services (v3.0)

This document maps the core tactical patterns implementation within the **Kontrakt** framework. It serves as the source of truth for the responsibilities and consistency rules of our domain's Aggregates and Domain Services.

## Aggregates in Kontrakt

Aggregates are clusters of domain objects treated as a single unit, ensuring consistency through the Aggregate Root.

### 1. The `TestSpecification` Aggregate
*(Package: `discovery.domain.aggregate`)*

* **Context:** Discovery & Planning
* **Aggregate Root:** `TestSpecification`
* **Responsibility:** Represents the immutable "Blueprint" or "Mission Plan" for a test. It binds the target class to its **Laws (ContractClauses)** and defines the dependency graph required for instantiation.
* **Composition:**
    * `DiscoveredTestTarget` (Value Object): Metadata about the SUT (System Under Test).
    * `List<ContractClause>` (Value Object): The parsed, immutable list of rules (derived from annotations) that the target must obey.
    * `DependencyMetadata` (Value Object): Defines strategy (`Real`, `Mock`, `Fake`) per constructor parameter.
    * `ComplianceStrategy` (Value Object): The specific testing approach (e.g., `InterfaceContractStrategy`).
* **Invariants:**
    * A specification must have a resolved `ComplianceStrategy`.
    * All constructor dependencies must be resolved.
    * `ContractClause`s are immutable once parsed; they cannot change during execution.

### 2. The `TestExecution` Aggregate
*(Package: `execution.domain.aggregate`)*

* **Context:** Execution
* **Aggregate Root:** `TestExecution`
* **Responsibility:** Orchestrates the **Dynamic Lifecycle** of a single simulation. It manages the isolated environment and ensures resources are created and destroyed atomically.
* **Collaborators (Services):**
    * **`TestInstanceFactory`:** To assemble the object graph.
    * **`ContractValidator`:** To enforce the `ContractClause`s.
* **Core Behaviors:**
    * `execute()`:
        1.  Validates state (Atomic check to prevent re-execution).
        2.  Creates an **EphemeralContext** via the Factory.
        3.  Runs the simulation loop (Generative/Scenario).
        4.  **Emits** `TestResultEvent`s via the Event Bus (Fire-and-Forget).
        5.  **Discards** the context (Immediate cleanup).
* **Invariants:**
    * An execution instance is single-use (cannot be re-run).
    * The `EphemeralContext` must never leak outside the `execute()` scope.

### 3. The `TestRun` Aggregate **[New]**
*(Package: `reporting.domain.aggregate`)*

* **Context:** Reporting
* **Aggregate Root:** `TestRun`
* **Responsibility:** Represents the **Session State** of the current test suite execution. It aggregates asynchronous events into a coherent statistical view.
* **Composition:**
    * `RunId` (Value Object): Unique identifier for the session.
    * `ReportingConfiguration` (Value Object): Policies for filtering and archiving.
    * `List<AssertionRecord>` (Entity): The collection of detailed results.
* **Core Behaviors:**
    * `recordResult(TestResultEvent)`: Appends a result and updates statistics (Total/Fail/Time).
    * `finalizeRun()`: closes the session and triggers the export.
* **Invariants:**
    * Statistics (Total/Fail) must always match the sum of `AssertionRecord`s.
    * A `TestRun` cannot be modified after it is finalized.

---

## Domain Services in Kontrakt

Stateless services that encapsulate domain logic involving multiple aggregates or complex algorithms.

### 1. Discovery Services

* **`TestDiscoverer`**
    * **Responsibility:** Coordinates the classpath scanning and specification creation.
    * **Logic:** Uses `ClasspathScanner` to find candidates and delegates to `StrategySelector` to assign the correct `ComplianceStrategy`.

* **`ClauseParser`** **[New]**
    * **Responsibility:** The translator that converts raw Java/Kotlin Annotations into domain-rich **`ContractClause`** objects.
    * **Logic:**
        * Maps `@IntRange(min=1)` -> `ContractClause(subject="param", predicate="range", params={min=1})`.
        * Extracts standard "human-readable" descriptions from templates.

### 2. Execution Services (The Engine)

* **`TestInstanceFactory` (The Assembler)**
    * **Responsibility:** Acts as a **Micro-DI Container**.
    * **Logic:**
        * Recursively resolves constructor parameters.
        * **Circular Dependency Detection:** Tracks the `dependencyPath` to prevent StackOverflow.
        * Delegates generation to `FixtureGenerator`.

* **`FixtureGenerator` (The Generator)**
    * **Responsibility:** The brain of the **Generative Testing** system.
    * **Logic:**
        * **Recursive Control:** Uses `GenerationContext` to manage recursion depth.
        * **Delegation:** Routes requests to specific generators (Object, Collection, Primitive).

* **`ContractValidator` (The Enforcer)** **[Updated]**
    * **Responsibility:** Compares runtime values against the pre-loaded `ContractClause`s.
    * **Logic:**
        * **Verification:** `Clause.predicate.test(ActualValue)`.
        * **Attribution:** If false, identifies the **Responsibility** (Class, Method, Parameter).
        * **Error Coding:** Assigns the standard `Error Code` (e.g., `CONTRACT.RANGE.MAX_EXCEEDED`).

* **`SnapshotSynthesizer`**
    * **Responsibility:** Converts the runtime object graph and method arguments into **executable code strings**.
    * **Logic:** Reverse-engineers the object state into a constructor call sequence for reproduction.

### 3. Reporting Services

* **`FailureCardRenderer`** **[New]**
    * **Responsibility:** Transforms raw `AssertionRecord` data into the structured "Failure Card" visualization for the Console.
    * **Logic:**
        * Applies ANSI coloring.
        * Formats the "Expected (Clause)" vs "Actual (Violation)" sections.
        * Generates Deep Links to source files (IDE integration).

* **`ReportExporter`**
    * **Responsibility:** Handles the I/O of writing the final reports.
    * **Logic:**
        * **Dashboard:** Renders the `index.html` (SPA).
        * **Archive:** Writes the Machine-Readable JSON Schema (`kontrakt-result.json`).
        * **CI/CD:** Generates `TEST-*.xml` compatible with JUnit standards.