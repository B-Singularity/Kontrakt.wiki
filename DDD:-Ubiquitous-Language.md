# 📚 DDD: Ubiquitous Language (v0.5.0)

> **Version:** v0.5.0 (Consolidated & Codebase Aligned)
> **Alignment:** Mapped strictly to `kotlin/discovery`, `kotlin/execution`, and `kotlin/reporting` packages.
> **Purpose:** Defines the shared vocabulary between the Codebase and the Domain Model.

---

## 1. Discovery Context
*(Package: `kotlin/discovery`)*

| Term | Definition | Code Mapping / Implementation |
| :--- | :--- | :--- |
| **Test Discoverer** | The Input Port responsible for finding test candidates and creating specifications. | `TestDiscoverer` (Port), `TestDiscovererImpl` (Service) |
| **Scanner Adapter** | The Adapter that interacts with the `ClassGraph` library to scan the classpath. | `ClassGraphScannerAdapter` |
| **Test Specification** | The **Aggregate Root** of discovery. It encapsulates the Target and the specific **Test Mode**s (`UserScenario`, `ContractAuto`, `DataCompliance`). | `TestSpecification` |
| **Test Mode** | The strategy determining *how* to test the target. | `TestSpecification.TestMode` |
| **- User Scenario** | Mode for running manually defined test methods annotated with `@KontraktTest`. | `TestMode.UserScenario` |
| **- Contract Auto** | Mode for verifying interface compliance/LSP against a `@Contract` definition. | `TestMode.ContractAuto` |
| **- Data Compliance** | Mode for verifying Structural Integrity and Validation Constraints of a `@DataContract` class. | `TestMode.DataCompliance` |
| **Target Candidate** | A class or interface identified as a potential test target. | `DiscoveredTestTarget` |
| **Contract Definition** | An interface defining behavioral expectations, annotated with `@Contract`. | `@Contract`, `Contract.kt` |
| **Data Contract Definition** | An interface defining data integrity constraints, annotated with `@DataContract`. | `@DataContract`, `DataContract.kt` |
| **Stateful Definition** | An interface defining state transition rules, annotated with `@Stateful`. | `@Stateful`, `Stateful.kt` |
| **Dependency Metadata** | Value Object describing a constructor parameter (Name, Type, Nullability). Used to decide between Generation and Mocking. | `DependencyMetadata` |
| **Discovery Policy** | Configuration object controlling how discovery is performed (e.g., ignoring specific packages). | `DiscoveryPolicy` |
| **Scan Scope** | Defines the boundary of the search (e.g., specific packages or classes). | `ScanScope` |

---

## 2. Execution Context (Generation Phase)
*(Package: `kotlin/execution/domain/service/generation` & `strategy`)*

| Term | Definition | Code Mapping / Implementation |
| :--- | :--- | :--- |
| **Instance Factory** | The Service that orchestrates the creation of the test instance by delegating to the `FixtureGenerator`. | `TestInstanceFactory` |
| **Fixture Generator** | The Core Service that recursively generates data. It manages the `GenerationContext` and strategy selection. | `FixtureGenerator` |
| **Generation Context** | A stateful Value Object tracking **Recursion History**, **Depth**, and the seeded **Random** instance. | `GenerationContext` |
| **Strategy Registry** | The list of available `TypeGenerator` implementations (Boolean, String, Object, etc.) checked in order. | `FixtureGenerator.generators` |
| **Recursive Guard** | The logic within `RecursiveGenerator` that detects cycles in `GenerationContext.history` and triggers a fallback. | `RecursiveGenerator` |
| **Fallback Mock** | The safety mechanism where `MockingEngine` is called when recursion is detected or generation fails. | `FixtureGenerator.handleRecursionFallback` |

---

## 3. Execution Context (Runtime & Validation Phase)
*(Package: `kotlin/execution/domain/service` & `validation` & `interceptor`)*

| Term | Definition | Code Mapping / Implementation |
| :--- | :--- | :--- |
| **Execution Plan** | The logical assembly of the Environment, Interceptors, and Executors ready to run. | *(Concept within `DefaultRuntimeFactory`)* |
| **Ephemeral Context** | A short-lived Entity holding the **live** `targetInstance` and its wired dependencies. Exists only during execution. | `EphemeralTestContext` |
| **Data Contract** | An interface-based definition of constraints (Regex, Range, Size) applied to Data Objects. | `@DataContract`, `Constraints.kt` |
| **Data Compliance** | The specific verification process that checks if a generated or actual instance satisfies the `@DataContract`. | `DataComplianceExecutor` |
| **Compliance Result** | The detailed outcome of a compliance check, containing the list of violated properties. | `DataComplianceResult` |
| **Interceptor Chain** | The pipeline of middleware (`ScenarioInterceptor`) that wraps the actual test execution. | `ScenarioExecutionChain` |
| **Result Resolver** | The Interceptor responsible for catching exceptions, determining the verdict, and creating the `AssertionRecord`. | `ResultResolverInterceptor` |
| **Auditing** | The process of recording `TraceEvent`s (Start, End, Exception) to a sink. | `AuditingInterceptor` |
| **Verdict Decider** | The Logic that maps specific Exceptions (Violation vs Config vs Internal) to a `TestStatus`. | `VerdictDecider` |

---

## 4. Reporting Context
*(Package: `kotlin/reporting` & `kotlin/execution/adapter/reporting`)*

| Term | Definition | Code Mapping / Implementation |
| :--- | :--- | :--- |
| **Result Publisher** | The Output Port for sending the final `TestResult` to external consumers. | `TestResultPublisher` |
| **Broadcaster** | The Adapter that multicasts the result to multiple reporters (Console, File, etc.). | `BroadcastingResultPublisher` |
| **Trace Sink** | The destination for audit logs. Can be Memory (for debugging) or File (for durability). | `TraceSink`, `RecyclingFileTraceSink` |
| **Source Location** | The exact File Name and Line Number extracted from a Stack Trace for debugging. | `SourceLocation` (VO), `ExceptionUtils` |
| **Failure Blame** | The classification of errors into **User Fault** (Config/Contract) or **Framework Fault** (Internal). | `TestStatus` (`FAILURE` vs `ERROR`) |
| **Reporter** | A component that formats and outputs the result (e.g., ANSI Console, JSON File). | `ConsoleReporter`, `JsonReporter` |