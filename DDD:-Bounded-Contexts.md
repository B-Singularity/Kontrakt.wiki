# 📚 DDD: Bounded Contexts & Components (v0.5.0)

> **Version:** v0.8.0 (Deep Codebase Alignment)
> **Scope:** Full mapping of `kotlin/discovery`, `kotlin/execution`, and `kotlin/reporting` packages.

---

## 1. Discovery Context (Static Analysis & Decision)
*(Package: `kotlin/discovery`)*

Responsible for analyzing the codebase to determine **what** to test and **how**. It translates raw class metadata into an immutable execution blueprint.

### 1-1. Scanning & Analysis
* **`ScannerAdapter` (`ClassGraphScannerAdapter`)**: The generic adapter wrapping `ClassGraph` to scan the classpath efficiently.
* **`TestDiscoverer` (`TestDiscovererImpl`)**: The core service that orchestrates the discovery process.
    * **Scope Control**: Uses `ScanScope` and `DiscoveryPolicy` to filter packages and classes.
    * **Dependency Resolution**: Analyzes constructor parameters to build `DependencyMetadata`, deciding between **Mocking** (Interfaces) and **Generation** (Concrete Classes).

### 1-2. Specification Assembly
* **`TestSpecification` (Aggregate Root)**: The immutable contract produced by discovery.
* **Test Mode Determination**:
    * **`UserScenario`**: Identified by `@KontraktTest` on classes.
    * **`ContractAuto`**: Identified by `@Contract` on interfaces.
    * **`DataCompliance`**: Identified by `@DataContract` on data classes.
* **`DiscoveredTestTarget`**: Encapsulates the target class, its qualified name, and loaded KClass.

---

## 2. Execution Context (The Simulation Engine)
*(Package: `kotlin/execution`)*

The core domain, architecturally divided into three specialized sub-domains: **Generation**, **Orchestration**, and **Validation**.

### 🏭 2-A. Generation Sub-domain (Fixture Factory)
*(Package: `domain/service/generation` & `domain/strategy/generation`)*

A robust factory system responsible for recursively creating object graphs.

* **Orchestration**:
    * **`TestInstanceFactory`**: High-level service that assembles the final System Under Test (SUT).
    * **`FixtureGenerator`**: The central engine managing the generation lifecycle and `GenerationContext`.
* **Recursive Control**:
    * **`GenerationContext`**: Tracks recursion `history`, `depth`, and the seeded `Random` instance.
    * **`RecursiveGenerator`**: A specialized strategy that acts as a **Guard**, detecting cycles and triggering the **Fallback Mock** mechanism.
* **Strategy Registry (TypeGenerators)**:
    * **Primitives**: `BooleanTypeGenerator`, `NumericTypeGenerator`, `StringTypeGenerator`.
    * **Structures**: `CollectionTypeGenerator`, `ArrayTypeGenerator`, `MapTypeGenerator`.
    * **Complex Types**: `ObjectGenerator` (POJO/Data Class), `SealedTypeGenerator`, `EnumTypeGenerator`.
    * **Time/Date**: `TimeTypeGenerator`.

### ⚡ 2-B. Orchestration Sub-domain (Runtime Pipeline)
*(Package: `domain/service/orchestration`, `interceptor`, `adapter/runtime`)*

Manages the lifecycle of a single test execution, ensuring isolation and observability.

* **Environment & State**:
    * **`ExecutionEnvironmentFactory`**: Creates isolated `ExecutionEnvironment`s with unique `WorkerId`s.
    * **`EphemeralTestContext`**: Holds the live instance and dependencies for the duration of the test.
    * **`ExecutionPolicy`**: Configuration for timeouts, audit levels, and seed values.
* **Interceptor Topology (`ScenarioExecutionChain`)**:
    * **`AuditingInterceptor`**: Captures `TraceEvent`s and flushes them to the `TraceSink`.
    * **`ResultResolverInterceptor`**: The "Brain" that catches exceptions, performs **Coordinate Mining** (via `ExceptionUtils`), and normalizes the result into an `AssertionRecord`.
* **Execution Infrastructure**:
    * **`DefaultScenarioExecutor`**: The terminal component using Reflection to invoke methods.
    * **`MockingEngine` / `MockitoEngineAdapter`**: Manages the lifecycle of mocks and fakes.
    * **`TraceSink` Pool**: `WorkerTraceSinkPool` manages `RecyclingFileTraceSink` instances for thread-safe logging.

### ⚖️ 2-C. Validation Sub-domain (Compliance & Verdict)
*(Package: `domain/service/validation`, `domain/strategy`)*

Responsible for enforcing contracts and interpreting results.

* **Compliance Executors**:
    * **`DataComplianceExecutor`**: Entry point for `@DataContract` verification.
    * **`ConstructorComplianceExecutor`**: Validates structural integrity and primary constructor constraints.
* **Validation Logic**:
    * **`ContractValidator`**: Validates `@Contract` interface compliance.
    * **`ContractConfigurationValidator`**: Checks for invalid configurations (e.g., private classes, missing constructors).
    * **`ValidationRule`**: Represents a single atomic rule to check.
* **Execution Strategies**:
    * **`ComplianceStrategy`**: Defines how to execute `DataCompliance` tests.
    * **`InterfaceContractStrategy`**: Defines how to execute `ContractAuto` tests.
    * **`ClassDataContractStrategy`**: Defines specific strategies for class-level contracts.
* **Verdict**:
    * **`VerdictDecider`**: Maps exceptions (e.g., `ContractViolationException`) to `TestStatus` (`FAILED`, `ERROR`, `PASSED`).

---

## 3. Reporting Context (Broadcasting & Output)
*(Package: `kotlin/reporting` & `adapter/outgoing`)*

Responsible for formatting, filtering, and broadcasting results to the outside world.

* **Broadcasting Architecture**:
    * **`BroadcastingResultPublisher`**: The adapter that multicasts `TestResult` to all registered reporters.
    * **`TestResultPublisher` (Port)**: The output port interface.
* **Reporters (Adapters)**:
    * **`ConsoleReporter`**: Renders ANSI-colored, developer-friendly output.
        * **`ConsoleTheme`**: Manages color schemes (Pass/Fail/Error).
        * **`ConsoleLayout`**: Controls the structure of the output (Cards, Trees).
    * **`JsonReporter`**: Serializes results to JSON for CI/CD integration.
    * **`HtmlReporter`**: Generates visual HTML reports (Skeleton/Draft).
* **Configuration**:
    * **`ReportFormat`**: Enum defining output formats (TEXT, JSON, HTML, XML).
    * **`ReportingDirectives`**: User options controlling verbosity and artifact generation.