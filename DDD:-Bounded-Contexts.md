# DDD: Bounded Contexts in Kontrakt

The `Kontrakt` framework is architecturally divided into the following Bounded Contexts. Each context represents a clear separation of responsibilities, as identified through our Event Storming process.

---

### 1. Discovery & Planning Context

This context is responsible for understanding *what* needs to be tested and creating an execution plan.

- **Core Responsibility:** To scan user code, discover all `Contracts` and their `Test Targets`, and build a comprehensive specification for each target.
- **Primary Aggregate:** `TestSpecification`
- **Ubiquitous Language:** `Contract`, `Test Target`, `Discovery`, `Test Specification`, `Classpath Scan`
- **Interactions:** Publishes a `(TestPlanCreated)` event.

---

### 2. Execution Context

This context is responsible for *running* a single, specific test according to the plan created in the Discovery & Planning Context.

- **Core Responsibility:** To create a live `TestContext`, execute the test logic against a `Test Target`, and produce a verifiable `TestResult`.
- **Primary Aggregate:** `TestExecution`
- **Ubiquitous Language:** `Test Context`, `Test Execution`, `Mock`, `Dependency Injection`, `Assertion`, `Test Result`, `Status`
- **Interactions:** Consumes a command to execute a test and publishes a `(TestExecutionFinished)` event.

---

### 3. Reporting Context

This context is responsible for aggregating all results and presenting them to the user.

- **Core Responsibility:** To consume all individual `TestResult`s and generate a final, human-readable `Report`.
- **Primary Aggregate:** `TestRunReport`
- **Ubiquitous Language:** `Report`, `Summary`, `Test Run`, `Status`
- **Interactions:** Consumes `(TestExecutionFinished)` events and produces the final output.