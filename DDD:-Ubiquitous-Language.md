# DDD: Ubiquitous Language for Kontrakt (v3.3)

**Updated for ADR-020 & Smart Diagnostics**

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. It reflects the architecture of the **Discovery**, **Generation**, **Execution**, and **Reporting** bounded contexts.

## 1. Initialization & Discovery
*(Bounded Context: Discovery)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Launcher** | The entry point that boots the framework without JUnit. It accepts arguments and triggers the scanning process. | `KontraktLauncher` |
| **Contract Clause** | An immutable object representing a single rule derived from an annotation (e.g., `@IntRange`). It contains the `Subject`, `Predicate`, and `Parameters`. | `The Law`, `Clause` |
| **Contract** | An interface marked with `@Contract` defining behavioral constraints using multiple `ContractClauses`. | `Behavioral Contract` |
| **Data Contract** | A class marked with `@DataContract` defining data integrity constraints. | `State Contract` |
| **Scan Scope** | The boundary within which the framework searches for contracts (e.g., `All`, `Packages`, `Classes`). | `Search Scope` |
| **Compliance Strategy** | The logic that determines *if* and *how* a class should be tested (e.g., `InterfaceContractStrategy`, `ClassDataContractStrategy`). | `Selection Strategy` |
| **Mocking Strategy** | The decision on how to resolve a dependency for the Test Target. Types: `Real`, `StatelessMock`, `StatefulFake`. | `Resolution Strategy` |
| **Test Target** | The concrete implementation (SUT) identified for testing. Wrapped in `DiscoveredTestTarget` metadata. | `SUT`, `Target Class` |
| **TestSpecification** | The immutable "Blueprint" containing the Target, its required dependencies, and the assigned strategies. | `Test Plan` |

## 2. Data Generation & Factory
*(Bounded Context: Generator)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Phase 1: Setup** | The critical lifecycle phase where the framework attempts to instantiate the Target and dependencies. **Failure here is fatal** and prevents execution. | `Creation Phase`, `Assembly` |
| **Fixture Generator** | The service responsible for automatically creating random data, mocks, and objects. **It must swallow internal exceptions** and retry using Fallbacks before failing. | `Auto-Fixture` |
| **Generative Fallback** | The logic where the Generator switches strategies (e.g., Real -> Mock) upon failure. This logic is protected from the central interceptor. | `Plan B`, `Retry Logic` |
| **Generation Request** | A Value Object encapsulating *what* to create (Type, Name, Annotations). | `Request DTO` |
| **Generation Context** | A stateful object tracking the **Recursion History** and providing the seeded `Random` instance. | `Recursion Context` |
| **Test Instance Factory** | The service that orchestrates **Phase 1**. It builds the object graph. Any exception escaping this service is considered a `Setup Failure`. | `DI Factory` |

## 3. Execution & Validation
*(Bounded Context: Execution)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Phase 2: Execution** | The lifecycle phase where the fully assembled test target is invoked and verified. Controlled by the Interceptor Chain. | `Runtime Phase`, `Driving` |
| **Result Resolver** | The **Central Brain** interceptor at the top of the chain. It catches all unhandled exceptions and normalizes them into `AssertionRecords`. | `ResultResolverInterceptor`, `Safety Net` |
| **Coordinate Mining** | The process of analyzing a Stack Trace or Context to extract the exact **File Name** and **Line Number** of an event. | `Source Mapping`, `Trace Analysis` |
| **Stack Trace Filter** | The logic that programmatically removes internal framework frames (e.g., `execution.*`, `reflect.*`) to reduce noise in the final report. | `Trace Sanitizer` |
| **Ephemeral Context** | A short-lived `Entity` holding the live Object Graph (Target + Dependencies) for a single test run. | `TestContext`, `Sandbox` |
| **Scenario Executor** | The terminal component that performs the actual `method.invoke()`. It is now stateless and throws exceptions raw (does not catch). | `DefaultScenarioExecutor`, `The Runner` |
| **Contract Validator** | The runtime service that verifies if a value complies with the `ContractClause`. | `Runtime Validator` |
| **Constructor Compliance** | A specialized verification process ensuring the Target's constructor correctly handles invalid inputs. | `Defensive Check` |

## 4. Reporting & Diagnosis
*(Bounded Context: Reporting)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Blame Assignment** | The logic determining whether a failure is the **User's fault** or a **Framework bug**. | `Responsibility`, `Fault Attribution` |
| **Setup Failure** | A failure in Phase 1 caused by **User Configuration** (e.g., Circular Dependency). The user must fix their code. | `Config Error`, `User Fault` |
| **Internal Error** | A crash caused by a **Framework Bug** (e.g., Uncaught NPE). The framework developer must fix this. Reported with a "Report Bug" banner. | `System Crash`, `Framework Fault` |
| **Source Coordinate** | A value object containing `FileName` and `LineNumber`. Guaranteed to be present for Failures; lazily calculated for Successes. | `File:Line`, `Location` |
| **Lazy Resolution** | The optimization strategy where successful tests only resolve coordinates if `Trace Mode` is active. | `Conditional Metadata` |
| **Failure Card** | The structured visual representation of a failure, separating "Expected Behavior" (Law) from "Actual Violation" (Fact). | `Console Card` |
| **Error Code** | A machine-readable, hierarchical identifier for the failure type (e.g., `CONTRACT.RANGE.MAX_EXCEEDED`). | `Violation Code` |
| **Attribution** | The explicit identification of the responsible party: Class, Method, and **Parameter**. | `Responsibility`, `Culprit` |
| **Synthetic Snapshot** | A generated string of executable code that reconstructs the exact method call and arguments used in a test. | `Code Snippet`, `Reproduction` |
| **AssertionRecord** | The persisted data object containing the `Status`, `Source Coordinate`, `Attribution`, and `Violation Details`. | `Test Result Log` |
| **Reporting Configuration** | User settings defining policies like `Archive Mode`, `Trace Mode`, and `Verbosity`. | `View Config` |