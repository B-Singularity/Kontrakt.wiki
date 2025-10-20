# DDD: Bounded Contexts in Kontrakt

The `Kontrakt` framework is architecturally divided into the following Bounded Contexts. Each context represents a clear separation of responsibilities, as identified through our Event Storming process.

---

### 1. Discovery & Planning Context

This context is responsible for understanding *what* needs to be tested and creating an execution plan.

- **Core Responsibility:** To scan user code, discover all `Contracts` and `Test Targets` (including VOs), and build a comprehensive `TestSpecification` for each target.

- **Primary Aggregate:** `TestSpecification`

- **Ubiquitous Language:** `Contract`, `Test Target`, `DiscoveredTestTarget`, `DependencyMetadata`, `TestSpecification`, `Classpath Scan`

- **Interactions:** Produces `TestSpecification`s to be consumed by the Execution Context.

---

### 2. Execution Context

This context is the core engine of the framework, responsible for running all types of tests based on the plans from the Discovery & Planning Context.

- **Core Responsibility:** This context fulfills the three core testing strategies of `Kontrakt`:
    - **Fully Automated Boundary Testing:** Automatically generates and executes boundary tests based on constraint annotations (e.g., `@IntRange`) on a `Contract`.

    - **Fully Automated Value Object Contract Testing:** Automatically generates and executes a standard suite of contract tests (equality, validation, etc.) for VOs marked with `@ValueObjectContract`.

    - **Assisted Behavior Testing:** Prepares the test environment (DI, Mocks) and executes user-written test logic for behavior tests defined with `@KontraktFor` and `@KontraktTest`.

- **Primary Aggregate:** `TestExecution`

- **Ubiquitous Language:** `TestContext`, `TestExecution`, `Mock`, `DependencyInjection`, `TestScenarioExecutor`, `AssertionRecord`, `TestStatus`, `TestResult`

- **Interactions:** Consumes `TestSpecification`s and produces `TestResult`s.

---

### 3. Reporting Context

This context is responsible for aggregating all results and presenting them to the user.

- **Core Responsibility:** To consume all individual `TestResult`s and generate a final, human-readable `Report`.

- **Primary Aggregate:** `TestRunReport`

- **Ubiquitous Language:** `Report`, `RunSummary`, `Test Run`, `TestResult`, `TestStatus`

- **Interactions:** Consumes `TestResult`s and produces the final user-facing output.