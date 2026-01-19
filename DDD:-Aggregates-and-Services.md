# 🏛️ DDD: Aggregates and Services (v0.5.0)

> **Version:** v0.5.0
> **Purpose:** Defines the responsibilities, invariants, and collaborations of the core Domain Objects within the Kontrakt framework.

---

## 1. 🧱 Aggregates (The Consistency Boundaries)

Aggregates are clusters of domain objects treated as a single unit. Changes to these objects must strictly adhere to transactional consistency rules.

### 1-1. The `TestSpecification` Aggregate
*(Package: `discovery.domain.aggregate`)*

* **Role:** **The Immutable Blueprint**. It represents the "Mission Plan" derived from static analysis.
* **Aggregate Root:** `TestSpecification`
* **Composition:**
    * `DiscoveredTestTarget` (Entity): Metadata about the SUT (System Under Test).
    * `Set<TestMode>` (VO): The execution strategies (`UserScenario`, `ContractAuto`, `DataCompliance`).
    * `List<DependencyMetadata>` (VO): Constructor parameter definitions and their resolved strategies.
    * `DiscoveryPolicy` (VO): Configuration rules applied during discovery.
* **Invariants:**
    * **Immutability:** Once created, a specification cannot be modified.
    * **Dependency Completeness:** `requiredDependencies` must strictly match the target's primary constructor signatures.
    * **Mode Validity:** A specification must have at least one valid `TestMode`.

### 1-2. The `TestExecution` Aggregate
*(Package: `execution.domain.aggregate`)*

* **Role:** **The Lifecycle Manager**. It orchestrates the isolation, resource allocation, and teardown of a single test simulation.
* **Aggregate Root:** `TestExecution`
* **Composition:**
    * `ExecutionEnvironment` (VO): Contains the `WorkerId` and `seed` for determinism.
    * `EphemeralTestContext` (Entity): Holds the live `targetInstance` and wired dependencies. **Exists only during the active phase.**
    * `ExecutionPolicy` (VO): Configuration for timeouts, max recursion depth, and audit levels.
* **Invariants:**
    * **Single Use:** An execution instance is atomic and cannot be reused (guaranteed by atomic state flags).
    * **Context Confinement:** The `EphemeralTestContext` must never leak outside the `execute()` scope.
    * **Phase Ordering:** **Phase 2 (Run)** cannot begin if **Phase 1 (Setup)** fails.

### 1-3. The `TestResult` Aggregate
*(Package: `execution.domain.vo.result`)*

* **Role:** **The Verdict**. It captures the final outcome, diagnostic data, and historical traces of an execution.
* **Aggregate Root:** `TestResult`
* **Composition:**
    * `TestStatus` (Enum): High-level verdict (`PASSED`, `FAILED`, `ERROR`).
    * `List<AssertionRecord>` (Entity): Detailed records of specific checks and violations.
    * `ExecutionTrace` (VO): The chronological log of events (if Auditing is enabled).
    * `Duration` (VO): Precise execution time.
* **Invariants:**
    * **Status Consistency:** If any `AssertionRecord` is `FAILED`, the parent `TestStatus` must be `FAILED`.
    * **Trace Integrity:** The trace must contain matching Start/End events.

---

## 2. ⚙️ Domain Services (The Business Logic)

Stateless services that encapsulate complex domain logic, orchestration, and algorithms.

### 2-1. Discovery Services

#### **`TestDiscoverer`** (`TestDiscovererImpl`)
* **Responsibility:** The **Architect**. Coordinates scanning and specification assembly.
* **Logic:**
    * **Deep Scanning:** Delegates to `ClassGraphScannerAdapter` to find candidates based on `ScanScope`.
    * **Mode Resolution:** Determines if a target is a Scenario (`@KontraktTest`), a Contract (`@Contract`), or a Data Object (`@DataContract`).
    * **Strategy Resolution:** Analyzes constructor parameters to decide between `MockingStrategy` (Interfaces) and `GenerationStrategy` (Concrete Classes).

### 2-2. Execution Services: Generation (Phase 1)

#### **`TestInstanceFactory`** (The Assembler)
* **Responsibility:** The **Orchestrator of Setup**. Acts as a specialized Micro-DI container.
* **Logic:**
    * **Cycle Detection:** Pre-validates the dependency graph (optional fast-fail).
    * **Delegation:** Calls `FixtureGenerator` to build the actual objects.
    * **Exception Translation:** Converts generation failures into `KontraktConfigurationException`.

#### **`FixtureGenerator`** (The Factory)
* **Responsibility:** The **Recursive Engine**. Creates complex object graphs automatically.
* **Logic:**
    * **Strategy Dispatch:** Iterates through `TypeGenerator` strategies (Boolean, String, Object) to find a match.
    * **Context Management:** Updates `GenerationContext` to track recursion depth and history.
    * **Recursion Guard:** If `RecursiveGenerator` detects a cycle, it triggers the **Fallback Mock** mechanism instead of throwing StackOverflowError.

### 2-3. Execution Services: Runtime (Phase 2)

#### **`ScenarioExecutionChain`** (The Pipeline)
* **Responsibility:** Manages the middleware topology.
* **Composition:**
    1.  **`AuditingInterceptor`**: Records `TraceEvent`s (Start, End, Exception) to the `TraceSink`.
    2.  **`ResultResolverInterceptor`**: The **Central Brain**.
        * **Coordinate Mining:** Uses `ExceptionUtils` to extract `File:Line` from stack traces.
        * **Verdict Decision:** Delegates to `VerdictDecider` to map Exceptions to `TestStatus`.
    3.  **`DataComplianceInterceptor`**: (If applicable) Triggers `DataComplianceExecutor`.
    4.  **`DefaultScenarioExecutor`**: The terminal node. Executes `method.invoke()`.

#### **`DataComplianceExecutor`** (The Validator)
* **Responsibility:** Enforces `@DataContract` constraints.
* **Logic:**
    * **Structural Validation:** Checks primary constructors and property visibility via `ConstructorComplianceExecutor`.
    * **Constraint Validation:** Fuzz-tests properties against defined ranges (Regex, Size, etc.).

#### **`VerdictDecider`** (The Judge)
* **Responsibility:** Maps raw exceptions to domain statuses.
* **Logic:**
    * `ContractViolationException` → **FAILURE** (User Assertion Error).
    * `KontraktConfigurationException` → **ERROR** (User Setup Error).
    * `KontraktInternalException` / `RuntimeException` → **ERROR** (Framework Bug).

### 2-4. Reporting Services

#### **`BroadcastingResultPublisher`** (The Broadcaster)
* **Responsibility:** Multicasts results to multiple outputs simultaneously.
* **Logic:**
    * Receives a `TestResult`.
    * Asynchronously pushes it to all registered `TestResultPublisher` implementations (Console, File, etc.).

#### **`ConsoleTheme` & `ConsoleLayout`** (The Renderer)
* **Responsibility:** Formats the `TestResult` for human consumption.
* **Logic:**
    * Applies ANSI colors based on `TestStatus`.
    * Renders the "Failure Card" with diffs and mined source coordinates.