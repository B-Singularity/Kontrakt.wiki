# DDD: Bounded Contexts in Kontrakt

The `Kontrakt` framework is architecturally divided into the following Bounded Contexts. Each context represents a clear separation of responsibilities, as identified through our Event Storming process.

---

### 1. Discovery & Planning Context

This context is responsible for understanding *what* needs to be tested and creating an execution plan.

- **Core Responsibility:** To scan user code, discover all `Contracts` and `Test Targets`, and build a comprehensive specification for each target.
- **Ubiquitous Language:** `Contract`, `Test Target`, `Discovery`, `Test Specification`, `Classpath Scan`
- **Interactions:** Publishes a `(TestPlanCreated)` event.

#### Aggregates in this Context:
- **`TestSpecification` Aggregate:**
  - **Aggregate Root:** `TestSpecification`
  - **Description:** Represents the immutable "plan" for a single `Test Target`. It contains all information needed *before* execution.
  - **Composition:**
    - `TargetClass` (Value Object)
    - A list of `DependencyMetadata` (Value Objects)

---

### 2. Execution Context

This context is responsible for *running* a single, specific test according to the plan created in the Discovery & Planning Context.

- **Core Responsibility:** To create a live `TestContext`, execute the test logic against a `Test Target`, and produce a verifiable `TestResult`.
- **Ubiquitous Language:** `Test Context`, `Test Execution`, `Mock`, `Dependency Injection`, `Assertion`, `Test Result`, `Status`
- **Interactions:** Consumes a command to execute a test and publishes a `(TestExecutionFinished)` event.

#### Aggregates in this Context:
- **`TestExecution` Aggregate:**
  - **Aggregate Root:** `TestExecution`
  - **Description:** Represents the stateful, live process of a single test run for one `Test Target`.
  - **Composition:**
    - `TestContext` (**Entity**): The live workspace for the execution, holding the test instance and its mocks. It has its own lifecycle (`prepare`, `cleanup`).
    - `TestResult` (Value Object): The final, immutable outcome of the execution.
    - A list of `AssertionRecord` (Value Objects): A log of each assertion made during the execution.

---

### 3. Reporting Context

This context is responsible for aggregating all results and presenting them to the user.

- **Core Responsibility:** To consume all individual `TestResult`s and generate a final, human-readable `Report`.
- **Ubiquitous Language:** `Report`, `Summary`, `Test Run`, `Status`
- **Interactions:** Consumes `(TestExecutionFinished)` events and produces the final output.

#### Aggregates in this Context:
- **`TestRunReport` Aggregate:**
  - **Aggregate Root:** `TestRunReport`
  - **Description:** Represents the final, aggregated result of the entire `Test Run`.
  - **Composition:**
    - A collection of all `TestResult`s (Value Objects)
    - `RunSummary` (Value Object, e.g., total tests passed/failed, total time)